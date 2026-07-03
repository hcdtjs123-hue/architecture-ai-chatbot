# Conversation Memory and Context Management

## 1. Memory Architecture

**Why Conversation Memory Matters:**
- User asks: "What's the leave policy?"
- Bot responds with 3-day-long policy
- User asks: "Can I take it in parts?"
- Without memory: Unclear what "it" refers to
- With memory: Reference previous context

## 2. Implementation

```python
class ConversationMemoryManager:
    MAX_CONTEXT_TURNS = 5  # Keep last 5 turns
    MAX_CONTEXT_TOKENS = 1000  # Max tokens for context
    
    async def get_conversation_context(
        self, 
        user_id: str,
        conversation_id: str
    ) -> List[Dict]:
        """Retrieve conversation history for context"""
        
        messages = await db.fetch("""
            SELECT sender, content, created_at
            FROM messages
            WHERE conversation_id = %s
            ORDER BY created_at DESC
            LIMIT %s
        """, conversation_id, self.MAX_CONTEXT_TURNS)
        
        # Reverse to get chronological order
        messages.reverse()
        
        # Truncate if too many tokens
        total_tokens = 0
        context = []
        for msg in messages:
            msg_tokens = len(msg["content"].split())
            if total_tokens + msg_tokens > self.MAX_CONTEXT_TOKENS:
                break
            context.append({
                "role": "user" if msg["sender"] == "user" else "assistant",
                "content": msg["content"]
            })
            total_tokens += msg_tokens
        
        return context
    
    async def summarize_old_context(
        self,
        conversation_id: str,
        turn_number: int
    ) -> Optional[str]:
        """Summarize old messages when context gets long"""
        
        if turn_number < self.MAX_CONTEXT_TURNS:
            return None
        
        # Get first N messages for summarization
        old_messages = await db.fetch("""
            SELECT content FROM messages
            WHERE conversation_id = %s
            ORDER BY created_at ASC
            LIMIT 10
        """, conversation_id)
        
        # Use LLM to summarize
        text_to_summarize = "\n".join([m["content"] for m in old_messages])
        
        summary = await llm.generate(f"""
            Summarize this conversation in 2-3 sentences:
            {text_to_summarize}
            
            Focus on: main topics discussed, questions asked, decisions made
        """)
        
        return summary
```

## 3. Context Window Management

```python
def build_message_with_history(
    user_query: str,
    conversation_context: List[Dict],
    retrieved_documents: List[Dict]
) -> List[Dict]:
    """Build LLM message list with conversation history and RAG context"""
    
    messages = [
        {"role": "system", "content": SYSTEM_PROMPT}
    ]
    
    # Add retrieved documents context
    doc_context = "\n".join([
        f"[{doc['title']}] {doc['text']}"
        for doc in retrieved_documents[:5]
    ])
    messages.append({
        "role": "user",
        "content": f"Reference documents:\n{doc_context}"
    })
    
    # Add conversation history (if any)
    for msg in conversation_context:
        messages.append(msg)
    
    # Add current query
    messages.append({
        "role": "user",
        "content": user_query
    })
    
    return messages
```

## 4. Special Cases

**Case 1: Topic Switch**
```
User: "What about sick leave?" (after discussing annual leave)
Memory: Understand this is a new sub-topic
Action: Don't repeat annual leave info; focus on sick leave
```

**Case 2: Contradictory Follow-up**
```
User: "How much annual leave? ... Actually, can I take it as half days?"
Memory: Recognize clarification; adjust previous answer
Action: Provide nuanced response (both full days and half days)
```

**Case 3: Long Conversation**
```
After 20+ turns: Conversation memory exhausted
Action: Summarize first 10 turns into brief summary
Use: [Summary of earlier discussion...] + Last 5 actual messages
```

---

**Document Version:** 1.0  
**Status:** Final
