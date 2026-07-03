# Document Ingestion Pipeline

## 1. Overview

The document ingestion pipeline transforms raw HR documents (PDFs, Word docs) into indexed, searchable vector embeddings stored in PostgreSQL + pgvector.

```mermaid
graph TB
    Input["Input File<br/>(PDF/DOCX)"]
    
    Step1["1. Upload & Validate<br/>(File type, size check)"]
    Step2["2. Extract Text<br/>(PDF parser)"]
    Step3["3. Clean & Normalize<br/>(Remove formatting)"]
    Step4["4. Chunk Document<br/>(Semantic splitting)"]
    Step5["5. Generate Embeddings<br/>(Gemini API)"]
    Step6["6. Store in PostgreSQL<br/>(Chunks + Embeddings)"]
    Step7["7. Index in pgvector<br/>(IVFFLAT)"]
    Step8["8. Notify Users<br/>(New policy available)"]
    
    Output["Ready for Retrieval"]
    
    Input --> Step1
    Step1 --> Step2
    Step2 --> Step3
    Step3 --> Step4
    Step4 --> Step5
    Step5 --> Step6
    Step6 --> Step7
    Step7 --> Step8
    Step8 --> Output
    
    style Step1 fill:#ffccbc
    style Step2 fill:#ffccbc
    style Step3 fill:#fff9c4
    style Step4 fill:#fff9c4
    style Step5 fill:#bbdefb
    style Step6 fill:#c8e6c9
    style Step7 fill:#c8e6c9
    style Step8 fill:#e1bee7
```

---

## 2. Step-by-Step Implementation

### 2.1 Upload and Validation

```python
class DocumentUploadService:
    MAX_FILE_SIZE = 50 * 1024 * 1024  # 50 MB
    ALLOWED_TYPES = {"application/pdf", "application/vnd.openxmlformats-officedocument.wordprocessingml.document"}
    
    async def validate_upload(self, file: UploadFile) -> Tuple[bool, Optional[str]]:
        """Validate uploaded file"""
        
        # Check file size
        contents = await file.read()
        if len(contents) > self.MAX_FILE_SIZE:
            return False, f"File too large. Max: {self.MAX_FILE_SIZE / 1024 / 1024}MB"
        
        # Check MIME type
        if file.content_type not in self.ALLOWED_TYPES:
            return False, f"Unsupported file type: {file.content_type}"
        
        # Check file isn't corrupted
        try:
            if file.content_type == "application/pdf":
                pdf_reader = PdfReader(io.BytesIO(contents))
                if len(pdf_reader.pages) == 0:
                    return False, "PDF has no pages"
        except Exception as e:
            return False, f"Invalid file: {str(e)}"
        
        return True, None
    
    async def save_file(self, file: UploadFile, document_id: str) -> str:
        """Save uploaded file to storage"""
        
        contents = await file.read()
        
        # Save to file system or cloud storage
        file_path = f"documents/{document_id}/{file.filename}"
        
        # Option 1: Local file system
        Path(f"storage/{document_id}").mkdir(parents=True, exist_ok=True)
        with open(f"storage/{file_path}", "wb") as f:
            f.write(contents)
        
        # Option 2: S3 (uncomment for production)
        # await s3_client.put_object(Bucket="hrbot-docs", Key=file_path, Body=contents)
        
        return file_path
```

### 2.2 Text Extraction

```python
class TextExtractorService:
    async def extract_from_pdf(self, file_path: str) -> str:
        """Extract text from PDF"""
        
        text_content = ""
        
        try:
            with open(f"storage/{file_path}", "rb") as f:
                pdf_reader = PdfReader(f)
                
                for page_num, page in enumerate(pdf_reader.pages):
                    text_content += f"\n--- Page {page_num + 1} ---\n"
                    text_content += page.extract_text()
        
        except Exception as e:
            log.error(f"PDF extraction failed: {e}")
            raise
        
        return text_content
    
    async def extract_from_docx(self, file_path: str) -> str:
        """Extract text from Word document"""
        
        text_content = ""
        
        try:
            from docx import Document
            doc = Document(f"storage/{file_path}")
            
            for para in doc.paragraphs:
                text_content += para.text + "\n"
            
            # Extract from tables
            for table in doc.tables:
                for row in table.rows:
                    for cell in row.cells:
                        text_content += cell.text + " "
                    text_content += "\n"
        
        except Exception as e:
            log.error(f"DOCX extraction failed: {e}")
            raise
        
        return text_content
    
    async def extract(self, file_path: str, file_type: str) -> str:
        """Route to appropriate extraction method"""
        
        if file_type == "pdf":
            return await self.extract_from_pdf(file_path)
        elif file_type == "docx":
            return await self.extract_from_docx(file_path)
        else:
            raise ValueError(f"Unsupported file type: {file_type}")
```

### 2.3 Text Cleaning

```python
class TextCleanerService:
    def clean_text(self, text: str) -> str:
        """Normalize and clean extracted text"""
        
        # Remove extra whitespace
        text = re.sub(r'\s+', ' ', text)
        
        # Remove special characters (but keep punctuation)
        text = re.sub(r'[\x00-\x08\x0B\x0C\x0E-\x1F\x7F]', '', text)
        
        # Fix common OCR errors
        text = text.replace("0O", "00")  # OCR confusion
        text = text.replace("lI", "ll")  # OCR confusion
        
        # Normalize unicode
        text = unicodedata.normalize('NFKD', text)
        
        return text.strip()
```

### 2.4 Document Chunking

```python
class DocumentChunkerService:
    def chunk_semantic(
        self,
        text: str,
        max_tokens: int = 1000,
        overlap_tokens: int = 100
    ) -> List[str]:
        """Chunk document semantically (by sentences, not just word count)"""
        
        # Split by sentence boundaries
        sentences = nltk.sent_tokenize(text)
        
        chunks = []
        current_chunk = []
        current_tokens = 0
        
        for sentence in sentences:
            sentence_tokens = len(sentence.split()) + 1
            
            # Check if adding this sentence exceeds max
            if current_tokens + sentence_tokens > max_tokens and current_chunk:
                # Save current chunk
                chunk_text = " ".join(current_chunk)
                chunks.append(chunk_text)
                
                # Start new chunk with overlap
                # Include last few sentences for context
                overlap_sentences = [s for s in current_chunk[-3:] if s]
                current_chunk = overlap_sentences
                current_tokens = sum(len(s.split()) for s in overlap_sentences)
            
            current_chunk.append(sentence)
            current_tokens += sentence_tokens
        
        # Add final chunk
        if current_chunk:
            chunks.append(" ".join(current_chunk))
        
        return chunks
    
    def chunk_with_metadata(
        self,
        text: str,
        title: str,
        category: str
    ) -> List[Dict]:
        """Chunk with metadata"""
        
        chunks_text = self.chunk_semantic(text)
        
        chunks_with_meta = []
        for i, chunk_text in enumerate(chunks_text):
            chunks_with_meta.append({
                "index": i,
                "text": chunk_text,
                "token_count": len(chunk_text.split()),
                "metadata": {
                    "source_title": title,
                    "source_category": category,
                    "chunk_index": i
                }
            })
        
        return chunks_with_meta
```

**Chunking Strategy Comparison:**
```
Strategy 1: Fixed size (e.g., 500 words)
- Pro: Simple, fast
- Con: Breaks mid-sentence; loses context

Strategy 2: Sentence-based (Chosen)
- Pro: Maintains sentence integrity; better context
- Con: Chunk sizes vary

Strategy 3: Recursive (by headers, then sentences)
- Pro: Preserves document structure
- Con: Complex; overhead may not justify benefit

For MVP: Use sentence-based + semantic overlap (strategy 2)
```

### 2.5 Embedding Generation

```python
class EmbeddingGenerationService:
    def __init__(self, embedding_service: EmbeddingService):
        self.embedding_service = embedding_service
    
    async def generate_embeddings_batch(
        self,
        chunks: List[Dict],
        batch_size: int = 100
    ) -> List[List[float]]:
        """Generate embeddings for all chunks"""
        
        embeddings = []
        
        # Process in batches (Gemini allows ~100 per request)
        for i in range(0, len(chunks), batch_size):
            batch = chunks[i:i + batch_size]
            chunk_texts = [c["text"] for c in batch]
            
            # Call embedding API
            batch_embeddings = await self.embedding_service.embed_documents(chunk_texts)
            embeddings.extend(batch_embeddings)
            
            log.info(f"Generated embeddings for batch {i // batch_size + 1}")
        
        return embeddings
    
    async def generate_with_retry(
        self,
        chunks: List[Dict],
        max_retries: int = 3
    ) -> List[List[float]]:
        """Generate embeddings with retry logic"""
        
        for attempt in range(max_retries):
            try:
                return await self.generate_embeddings_batch(chunks)
            except RateLimitError as e:
                if attempt < max_retries - 1:
                    wait_time = 2 ** attempt
                    log.warning(f"Rate limited. Retry in {wait_time}s")
                    await asyncio.sleep(wait_time)
                else:
                    raise
```

### 2.6 Storage in PostgreSQL

```python
class DocumentStorageService:
    def __init__(self, db_pool):
        self.pool = db_pool
    
    async def store_document_and_chunks(
        self,
        title: str,
        category: str,
        file_path: str,
        chunks_with_meta: List[Dict],
        embeddings: List[List[float]],
        uploaded_by_user_id: str
    ) -> str:
        """Store document, chunks, and embeddings in database"""
        
        async with self.pool.acquire() as conn:
            async with conn.transaction():
                # 1. Insert document
                document_id = await conn.fetchval("""
                    INSERT INTO documents (title, category, version, source_url, uploaded_by)
                    VALUES ($1, $2, 1, $3, $4)
                    RETURNING document_id
                """, title, category, file_path, uploaded_by_user_id)
                
                # 2. Insert chunks (batch)
                chunk_ids = []
                for chunk in chunks_with_meta:
                    chunk_id = await conn.fetchval("""
                        INSERT INTO document_chunks (
                            document_id, chunk_index, text_content, token_count, metadata
                        )
                        VALUES ($1, $2, $3, $4, $5)
                        RETURNING chunk_id
                    """, 
                    document_id, 
                    chunk["index"],
                    chunk["text"],
                    chunk["token_count"],
                    json.dumps(chunk["metadata"])
                    )
                    chunk_ids.append(chunk_id)
                
                # 3. Insert embeddings (batch)
                for chunk_id, embedding in zip(chunk_ids, embeddings):
                    await conn.execute("""
                        INSERT INTO embeddings (chunk_id, embedding, model)
                        VALUES ($1, $2::vector, $3)
                    """,
                    chunk_id,
                    f"[{','.join(map(str, embedding))}]",  # Convert to pgvector format
                    "gemini-embedding-002"
                    )
        
        return document_id
```

---

## 3. Ingestion Flow Handler

```python
@app.post("/api/v1/documents/upload")
async def upload_document(
    file: UploadFile = File(...),
    title: str = Form(...),
    category: str = Form(...)
) -> Dict:
    """API endpoint to upload new HR document"""
    
    user_id = get_current_user().id
    
    # Step 1: Validate
    is_valid, error = await upload_service.validate_upload(file)
    if not is_valid:
        raise HTTPException(status_code=400, detail=error)
    
    document_id = str(uuid.uuid4())
    
    try:
        # Step 2: Save file
        file_path = await upload_service.save_file(file, document_id)
        
        # Step 3: Extract text
        text_content = await text_extractor.extract(file_path, file.content_type.split("/")[-1])
        
        # Step 4: Clean
        text_content = text_cleaner.clean_text(text_content)
        
        # Step 5: Chunk
        chunks = chunker.chunk_with_metadata(text_content, title, category)
        
        # Step 6: Generate embeddings
        embeddings = await embedding_service.generate_with_retry(chunks)
        
        # Step 7: Store
        doc_id = await storage_service.store_document_and_chunks(
            title, category, file_path, chunks, embeddings, user_id
        )
        
        # Step 8: Notify users
        await notify_users_new_document(title, category)
        
        return {
            "status": "success",
            "document_id": doc_id,
            "chunks": len(chunks),
            "message": f"Document '{title}' uploaded successfully"
        }
    
    except Exception as e:
        log.error(f"Document ingestion failed: {e}")
        raise HTTPException(status_code=500, detail="Upload failed")
```

---

## 4. Ingestion Performance

**Phase 1 (100 documents, ~50K chunks):**

| Step | Duration | Bottleneck |
|------|----------|-----------|
| Validation | <100ms | File I/O |
| Text extraction | 2-5s | PDF parsing (depends on size) |
| Cleaning | <500ms | Regex processing |
| Chunking | <1s | Sentence tokenization |
| Embedding generation | 30-60s | Gemini API (network bound) |
| Database storage | <1s | PostgreSQL write |
| pgvector indexing | Auto (async) | - |
| **Total** | ~40-70s | Embedding API |

**Optimization Strategies:**
1. Parallelize embedding generation across documents
2. Batch embeddings in single API call (200 chunks max)
3. Async processing (don't block user; show progress)
4. Re-index pgvector during off-peak hours (optional)

---

**Document Version:** 1.0  
**Status:** Final
