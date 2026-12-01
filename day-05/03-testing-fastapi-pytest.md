# Bài 03: Kiểm thử FastAPI toàn diện với `pytest` & `TestClient`

> **Mục tiêu:** Viết Integration Tests cho toàn bộ API FastAPI (CRUD, AuthN/AuthZ, Middleware) bằng `TestClient`, chạy trên SQLite In-Memory siêu nhanh và tách biệt hoàn toàn khỏi database thật nhờ `app.dependency_overrides`.

---

## 1. Công cụ kiểm thử FastAPI

FastAPI cung cấp sẵn `TestClient` (xây dựng trên nền `httpx`), cho phép gọi trực tiếp các endpoint của app trong bộ nhớ mà **không cần khởi chạy server Uvicorn thật**.

```powershell
# Cài đặt nhóm dev dependencies
uv add --dev pytest httpx
```

---

## 2. Thiết lập `tests/conftest.py` (DB In-Memory & TestClient)

Sử dụng `sqlite:///:memory:` + `StaticPool` để mỗi lần chạy `pytest`, dữ liệu test được tạo mới hoàn toàn trong RAM và tự động biến mất khi test xong:

```python
# tests/conftest.py
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import StaticPool

from app.database import Base, get_db
from app.main import app
from app.core.deps import CurrentUser, get_current_user

# 1. Tạo Engine SQLite In-Memory dùng chung cho 1 phiên test
TEST_DATABASE_URL = "sqlite:///:memory:"
test_engine = create_engine(
    TEST_DATABASE_URL,
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=test_engine)

@pytest.fixture(name="db_session")
def db_session_fixture():
    Base.metadata.create_all(bind=test_engine)
    db = TestingSessionLocal()
    try:
        yield db
    finally:
        db.close()
        Base.metadata.drop_all(bind=test_engine)

@pytest.fixture(name="client")
def client_fixture(db_session):
    def override_get_db():
        yield db_session

    # Ghi đè dependency DB thật bằng DB In-Memory
    app.dependency_overrides[get_db] = override_get_db
    with TestClient(app) as c:
        yield c
    # Dọn dẹp sau khi test xong
    app.dependency_overrides.clear()
```

---

## 3. Kiểm thử CRUD, Middleware & AuthZ (`tests/test_documents.py`)

### 3.1. Test tạo và đọc Document + kiểm tra Header từ Middleware
```python
def test_create_and_get_document(client: TestClient):
    payload = {
        "title": "RAG Architecture Guide",
        "source": "PDF",
        "raw_content": "Nội dung hướng dẫn chi tiết về hệ thống RAG doanh nghiệp."
    }
    response = client.post("/documents/", json=payload)

    assert response.status_code == 201
    data = response.json()
    assert data["title"] == "RAG Architecture Guide"
    assert data["char_count"] == len(payload["raw_content"])
    assert "id" in data

    # Kiểm tra Middleware đã gắn X-Request-ID
    assert "X-Request-ID" in response.headers
    assert "X-Process-Time-Ms" in response.headers

    # Gọi GET kiểm tra lại
    get_res = client.get(f"/documents/{data['id']}")
    assert get_res.status_code == 200
    assert get_res.json()["id"] == data["id"]
```

### 3.2. Test phân quyền AuthZ bằng cách Override `get_current_user`
Thay vì phải gọi API `/auth/login` trong mọi bài test, ta có thể override trực tiếp `get_current_user` để giả lập user có role `viewer` vs `admin`:

```python
from app.core.deps import CurrentUser, get_current_user
from app.main import app

def test_viewer_cannot_delete_document(client: TestClient):
    # Giả lập user đang đăng nhập có role = "viewer"
    app.dependency_overrides[get_current_user] = lambda: CurrentUser(
        user_id="user_01",
        role="viewer"
    )

    response = client.delete("/documents/1")
    assert response.status_code == 403  # Forbidden

def test_admin_can_delete_document(client: TestClient):
    # Giả lập user đang đăng nhập có role = "admin"
    app.dependency_overrides[get_current_user] = lambda: CurrentUser(
        user_id="admin_01",
        role="admin"
    )

    # Tạo document trước rồi xóa
    create_res = client.post("/documents/", json={
        "title": "Temp Doc",
        "source": "Web",
        "raw_content": "Nội dung tạm thời để test xóa."
    })
    doc_id = create_res.json()["id"]

    delete_res = client.delete(f"/documents/{doc_id}")
    assert delete_res.status_code == 204
```

### 3.3. Test Validation Error (`422 Unprocessable Entity`)
```python
def test_create_document_invalid_title_returns_422(client: TestClient):
    response = client.post("/documents/", json={
        "title": "ab",  # Quá ngắn (< min_length=3)
        "source": "PDF",
        "raw_content": "Nội dung đủ dài để pass validation."
    })
    assert response.status_code == 422
```

---

## 4. Chạy Test Suite & Đo Coverage

```powershell
# Chạy toàn bộ test suite
uv run pytest -v

# Cài thêm pytest-cov nếu muốn đo độ phủ code (Code Coverage)
uv add --dev pytest-cov
uv run pytest --cov=app --cov-report=term-missing
```
