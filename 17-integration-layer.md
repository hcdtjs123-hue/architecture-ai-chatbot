# Integration Layer Architecture

## 1. HRIS Integration

```python
class HRISIntegrationService:
    """Integrate with company HRIS system"""
    
    def __init__(self, api_base_url: str, api_key: str):
        self.api_base_url = api_base_url
        self.headers = {"Authorization": f"Bearer {api_key}"}
        self.cache = {}
    
    async def get_employee(self, employee_id: str) -> Dict:
        """GET /api/employees/{id}"""
        cache_key = f"employee:{employee_id}"
        
        if cache_key in self.cache:
            return self.cache[cache_key]
        
        async with httpx.AsyncClient() as client:
            response = await client.get(
                f"{self.api_base_url}/employees/{employee_id}",
                headers=self.headers
            )
            
            if response.status_code == 200:
                data = response.json()
                self.cache[cache_key] = data
                # TTL: 5 minutes
                asyncio.create_task(self.clear_cache_later(cache_key, 300))
                return data
            else:
                raise HRISAPIError(f"Failed to fetch employee: {response.status_code}")
    
    async def clear_cache_later(self, key: str, ttl: int):
        await asyncio.sleep(ttl)
        self.cache.pop(key, None)
```

## 2. Email Integration (Notifications)

```python
class EmailNotificationService:
    def __init__(self, smtp_config: Dict):
        self.smtp = smtp_config
    
    async def send_notification(
        self,
        recipient: str,
        subject: str,
        body: str,
        html_body: Optional[str] = None
    ):
        """Send email notification"""
        
        async with aiosmtplib.SMTP(hostname=self.smtp["host"]) as smtp:
            message = EmailMessage()
            message["From"] = self.smtp["from_email"]
            message["To"] = recipient
            message["Subject"] = subject
            message.set_content(body)
            
            if html_body:
                message.add_alternative(html_body, subtype="html")
            
            await smtp.send_message(message)
    
    async def notify_new_policy(self, title: str):
        """Notify all users of new policy"""
        
        users = await db.fetch("SELECT email FROM users WHERE status = 'active'")
        
        for user in users:
            await self.send_notification(
                recipient=user["email"],
                subject=f"New HR Policy: {title}",
                body=f"A new policy '{title}' has been added. Ask the HR bot for details!"
            )
```

## 3. WhatsApp Gateway (OpenWA)

```python
class WhatsAppGatewayService:
    def __init__(self, openwa_api_url: str):
        self.api_url = openwa_api_url
    
    async def send_message(
        self,
        whatsapp_id: str,
        message_text: str
    ) -> bool:
        """Send WhatsApp message via OpenWA"""
        
        async with httpx.AsyncClient() as client:
            response = await client.post(
                f"{self.api_url}/api/send",
                json={
                    "chatId": whatsapp_id,
                    "body": message_text
                }
            )
            
            return response.status_code == 200
    
    async def send_with_retry(
        self,
        whatsapp_id: str,
        message_text: str,
        max_retries: int = 3
    ) -> bool:
        """Send with exponential backoff"""
        
        for attempt in range(max_retries):
            try:
                return await self.send_message(whatsapp_id, message_text)
            except Exception as e:
                if attempt < max_retries - 1:
                    await asyncio.sleep(2 ** attempt)
                else:
                    log.error(f"Failed to send WhatsApp message: {e}")
                    return False
```

## 4. Webhook Verification (Security)

```python
class WebhookVerifier:
    def __init__(self, secret_key: str):
        self.secret = secret_key
    
    def verify_openwa_webhook(
        self,
        body: bytes,
        signature: str
    ) -> bool:
        """Verify OpenWA webhook signature"""
        
        computed_signature = hmac.new(
            self.secret.encode(),
            body,
            hashlib.sha256
        ).hexdigest()
        
        return hmac.compare_digest(computed_signature, signature)

@app.post("/webhooks/whatsapp")
async def receive_whatsapp_message(
    request: Request,
    message: WhatsAppMessage
):
    """Receive and process WhatsApp message"""
    
    # Verify signature
    signature = request.headers.get("X-Signature")
    body = await request.body()
    
    if not webhook_verifier.verify_openwa_webhook(body, signature):
        raise HTTPException(status_code=401, detail="Invalid signature")
    
    # Process message
    await process_incoming_message(message)
```

## 5. API Circuit Breaker (Fault Tolerance)

```python
class CircuitBreaker:
    def __init__(self, failure_threshold: int = 5, timeout: int = 60):
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.failure_count = 0
        self.last_failure_time = None
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN
    
    async def call(self, func, *args, **kwargs):
        """Execute function with circuit breaker protection"""
        
        if self.state == "OPEN":
            if time.time() - self.last_failure_time > self.timeout:
                self.state = "HALF_OPEN"
            else:
                raise CircuitBreakerOpen("Circuit breaker is open")
        
        try:
            result = await func(*args, **kwargs)
            self.on_success()
            return result
        except Exception as e:
            self.on_failure()
            raise
    
    def on_success(self):
        self.failure_count = 0
        self.state = "CLOSED"
    
    def on_failure(self):
        self.failure_count += 1
        self.last_failure_time = time.time()
        
        if self.failure_count >= self.failure_threshold:
            self.state = "OPEN"
            log.error("Circuit breaker opened")

# Usage
hris_circuit_breaker = CircuitBreaker(failure_threshold=5)

async def get_employee_safe(employee_id: str):
    return await hris_circuit_breaker.call(
        hris_service.get_employee,
        employee_id
    )
```

---

**Document Version:** 1.0  
**Status:** Final
