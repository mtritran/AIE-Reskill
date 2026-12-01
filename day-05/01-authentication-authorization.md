# Bài 01: Authentication (AuthN) & Authorization (AuthZ) trong FastAPI

> **Mục tiêu:** Phân biệt rõ AuthN vs AuthZ, triển khai xác thực bằng JWT (JSON Web Token) theo chuẩn `OAuth2PasswordBearer` và phân quyền RBAC (Role-Based Access Control) qua `Depends()`.

---

## 1. Phân biệt AuthN và AuthZ

| Khái niệm | Câu hỏi trả lời | Ví dụ trong hệ thống AI Agent |
| :--- | :--- | :--- |
| **Authentication (AuthN)** | *"Bạn là ai?"* | Xác minh `username/password` hoặc giải mã `JWT Bearer Token` để biết `user_id = 42`. |
| **Authorization (AuthZ)** | *"Bạn được phép làm gì?"* | User thường chỉ được đọc tài liệu (`read`), chỉ `admin` mới được xóa tài liệu hoặc gọi tool `refund_payment` (`write`). |

```powershell
# Cài đặt thư viện JWT và băm mật khẩu (qua uv)
uv add pyjwt "pwdlib[argon2]" python-multipart
```

---

## 2. Password Hashing & Tạo JWT Token (`core/security.py`)

Tuyệt đối không lưu mật khẩu dạng plain text vào database. Dùng thuật toán **Argon2** (qua `pwdlib`) để hash và **HS256** (qua `PyJWT`) để ký token:

```python
# app/core/security.py
from datetime import datetime, timedelta, timezone
import jwt
from pwdlib import PasswordHash

SECRET_KEY = "change-this-to-a-strong-env-secret-key"  # Luôn đọc từ .env trong thực tế!
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 60

password_hash = PasswordHash.recommended()

def hash_password(plain_password: str) -> str:
    return password_hash.hash(plain_password)

def verify_password(plain_password: str, hashed_password: str) -> bool:
    return password_hash.verify(plain_password, hashed_password)

def create_access_token(subject: str, role: str) -> str:
    expire = datetime.now(timezone.utc) + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    payload = {
        "sub": subject,   # Định danh user (user_id hoặc email)
        "role": role,     # Vai trò để phục vụ AuthZ
        "exp": expire     # Thời điểm hết hạn bắt buộc
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)
```

---

## 3. AuthN: Dependency `get_current_user` với `OAuth2PasswordBearer`

`OAuth2PasswordBearer` giúp Swagger UI tự động hiển thị nút **"Authorize" (ổ khóa)** để nhập token khi test API:

```python
# app/core/deps.py
from typing import Annotated
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
import jwt
from pydantic import BaseModel
from app.core.security import ALGORITHM, SECRET_KEY

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/login")

class CurrentUser(BaseModel):
    user_id: str
    role: str

def get_current_user(token: Annotated[str, Depends(oauth2_scheme)]) -> CurrentUser:
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Token không hợp lệ hoặc đã hết hạn",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        user_id: str | None = payload.get("sub")
        role: str | None = payload.get("role")
        if user_id is None or role is None:
            raise credentials_exception
        return CurrentUser(user_id=user_id, role=role)
    except jwt.PyJWTError:
        raise credentials_exception
```

---

## 4. AuthZ: Phân quyền theo Role (RBAC) bằng Dependency Factory

Ta viết một **Higher-Order Function** trả về một Dependency kiểm tra quyền (kết hợp kiến thức Day 1 + Day 3):

```python
# app/core/deps.py (tiếp)
def require_roles(*allowed_roles: str):
    """Dependency Factory kiểm tra user có thuộc danh sách role được phép hay không."""
    def role_checker(user: Annotated[CurrentUser, Depends(get_current_user)]) -> CurrentUser:
        if user.role not in allowed_roles:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Quyền '{user.role}' không được phép thực hiện thao tác này"
            )
        return user
    return role_checker
```

### Áp dụng vào Router:
```python
from fastapi import APIRouter, Depends, status

router = APIRouter(prefix="/documents", tags=["Documents"])

# Bất kỳ user nào đã đăng nhập đều xem được
@router.get("/")
def list_docs(user: Annotated[CurrentUser, Depends(get_current_user)]):
    return {"requested_by": user.user_id, "items": []}

# Chỉ admin mới được phép xóa tài liệu!
@router.delete("/{doc_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_doc(
    doc_id: int,
    admin_user: Annotated[CurrentUser, Depends(require_roles("admin"))]
):
    return None
```

> [!TIP]
> **Gắn với hệ thống AI Agent:**  
> Khi Agent gọi tool hoặc truy vấn RAG, luôn truyền `current_user.user_id` và `current_user.role` xuống tầng Service/RAG để lọc tài liệu theo quyền (Metadata ACL) — tránh rò rỉ dữ liệu phòng ban khác!
