# Security and Compliance

## 1. Authentication & Authorization

**JWT Implementation:**
```python
from fastapi import Depends
from jose import JWTError, jwt

SECRET_KEY = os.getenv("JWT_SECRET")
ALGORITHM = "HS256"

def create_access_token(user_id: str, role: str, expires_hours: int = 24):
    payload = {
        "sub": user_id,
        "role": role,
        "exp": datetime.utcnow() + timedelta(hours=expires_hours),
        "iat": datetime.utcnow()
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

async def get_current_user(token: str = Depends(oauth2_scheme)):
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        user_id = payload.get("sub")
        if not user_id:
            raise HTTPException(status_code=401)
    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid token")
    return user_id
```

**RBAC (Role-Based Access Control):**
```python
ROLE_PERMISSIONS = {
    "employee": ["chat", "view_own_data"],
    "hr": ["chat", "upload_documents", "view_analytics"],
    "admin": ["*"]  # All permissions
}

def check_permission(required_permission: str):
    async def check(user: User = Depends(get_current_user)):
        perms = ROLE_PERMISSIONS.get(user.role, [])
        if required_permission not in perms and "*" not in perms:
            raise HTTPException(status_code=403, detail="Permission denied")
        return user
    return check

@app.post("/api/v1/documents/upload")
async def upload_document(user = Depends(check_permission("upload_documents"))):
    # Only HR and Admin can upload
    pass
```

## 2. Encryption

**At Rest:**
```sql
-- Database encryption (if using cloud provider)
-- AWS RDS: Enable "Enable encryption" option
-- Azure: Always Encrypted feature
-- GCP: Customer-managed encryption keys (CMEK)

-- Application-level encryption for sensitive fields
CREATE EXTENSION pgcrypto;

-- Encrypt PII
UPDATE users SET email = pgp_sym_encrypt(email, 'password_key') WHERE role != 'admin';
```

**In Transit:**
```python
# HTTPS/TLS 1.2+
app.add_middleware(HTTPSRedirectMiddleware)
app.add_middleware(TrustedHostMiddleware, allowed_hosts=["example.com"])

# Secure cookies
SECURE_COOKIE_SETTINGS = {
    "secure": True,
    "httponly": True,
    "samesite": "strict"
}
```

## 3. PII Protection

```python
class PIIDetector:
    PATTERNS = {
        "email": r"[\w\.-]+@[\w\.-]+\.\w+",
        "phone": r"\b\d{3}[-.]?\d{3}[-.]?\d{4}\b",
        "ssn": r"\b\d{3}-\d{2}-\d{4}\b",
        "employee_id": r"\bEMP\d{4}\b"
    }
    
    def detect_pii(self, text: str) -> List[Tuple[str, str]]:
        matches = []
        for pii_type, pattern in self.PATTERNS.items():
            for match in re.finditer(pattern, text):
                matches.append((pii_type, match.group()))
        return matches
    
    def mask_pii(self, text: str) -> str:
        for pii_type, pattern in self.PATTERNS.items():
            text = re.sub(pattern, f"[{pii_type.upper()}]", text)
        return text

# Usage
pii_detector = PIIDetector()
masked = pii_detector.mask_pii(query_text)
await audit_log_dao.log_query(masked_query=masked)
```

## 4. Rate Limiting

```python
from slowapi import Limiter

limiter = Limiter(key_func=get_user_id)

@app.post("/api/v1/chat")
@limiter.limit("100/minute")  # 100 requests per minute per user
async def chat(request: Request, message: ChatRequest):
    pass
```

## 5. SQL Injection Prevention

```python
# Use parameterized queries (never string concatenation)
query = "SELECT * FROM users WHERE user_id = %s"
result = await db.fetch(query, user_id)  # SAFE

# NOT: f"SELECT * FROM users WHERE user_id = '{user_id}'" (UNSAFE)
```

## 6. OWASP Top 10 Compliance

| Vulnerability | Mitigation |
|---|---|
| Injection | Parameterized queries, input validation |
| Authentication | JWT tokens, OTP for first login |
| Sensitive Data | Encryption at rest/transit, PII masking |
| XML External Entities | Use XML libraries without entity expansion |
| Broken Access | RBAC, permission checks on every endpoint |
| Security Misconfiguration | Disable debug mode, secure headers (CSP, X-Frame-Options) |
| XSS | Content Security Policy, input sanitization |
| CSRF | CSRF tokens, SameSite cookies |
| Vulnerable Components | Dependency scanning (Dependabot) |
| Insufficient Logging | Comprehensive audit logs, alerting |

## 7. Secrets Management

```python
# NOT in code:
DATABASE_PASSWORD = "my_password"  # BAD

# Use environment variables or vault:
from dotenv import load_dotenv
load_dotenv()
DATABASE_PASSWORD = os.getenv("DB_PASSWORD")

# Or use HashiCorp Vault:
from hvac import Client
vault = Client()
secret = vault.secrets.kv.read_secret_version(path='hrbot/db')
DATABASE_PASSWORD = secret['data']['data']['password']
```

---

**Document Version:** 1.0  
**Status:** Final
