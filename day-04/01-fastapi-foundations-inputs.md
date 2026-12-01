# Bài 01: FastAPI Foundations & Input Handling

> **Mục tiêu:** Nắm vững kiến trúc ASGI của FastAPI, cách khởi chạy server với Uvicorn, định nghĩa endpoints và xử lý chuẩn xác các loại đầu vào (Path, Query, Request Body, Headers).

---

## 1. Tại sao FastAPI là chuẩn mực cho AI Backend?

1. **Hiệu năng cao (ASGI):** Hỗ trợ `async/await` tự nhiên, xử lý tốt các tác vụ I/O-bound như gọi LLM API, truy vấn Vector DB hay streaming tokens.
2. **Type Hints là cốt lõi:** Tự động validate dữ liệu đầu vào/ra dựa trên Python Type Hints và Pydantic.
3. **Tài liệu API tự động (Swagger UI & ReDoc):** Truy cập ngay `/docs` để kiểm thử API trực quan mà không cần viết tài liệu thủ công.

```powershell
# Cài đặt FastAPI và Uvicorn (qua uv)
uv add "fastapi[standard]"
```

---

## 2. Ứng dụng FastAPI đầu tiên & Vòng đời Request

```python
# main.py
from fastapi import FastAPI

app = FastAPI(
    title="AI Agent Backend API",
    version="1.0.0",
    description="Service nền tảng cho hệ thống Agentic RAG"
)

@app.get("/health", tags=["System"])
async def health_check():
    return {"status": "ok", "service": "ai-agent-backend"}
```

Chạy server ở chế độ phát triển (tự động reload khi sửa code):
```powershell
uv run fastapi dev main.py
# Hoặc dùng uvicorn trực tiếp:
uv run uvicorn main:app --reload --port 8000
```
Mở trình duyệt vào `http://127.0.0.1:8000/docs` để xem Swagger UI.

---

## 3. Xử lý các loại Input trong FastAPI

### 3.1. Path Parameters (Tham số trong đường dẫn)
Dùng để định danh một tài nguyên cụ thể (ví dụ: `session_id`, `document_id`).

```python
@app.get("/sessions/{session_id}")
async def get_session(session_id: int):
    # FastAPI tự ép kiểu sang int. Nếu truyền chữ "/sessions/abc" -> tự trả lỗi 422!
    return {"session_id": session_id}
```

### 3.2. Query Parameters (Tham số sau dấu `?`)
Dùng để lọc, phân trang, sắp xếp hoặc cấu hình tùy chọn (ví dụ: `?skip=0&limit=10&model=gpt-4o`).

```python
from fastapi import Query

@app.get("/documents")
async def list_documents(
    skip: int = Query(default=0, ge=0, description="Vị trí bắt đầu"),
    limit: int = Query(default=10, ge=1, le=100, description="Số lượng tối đa"),
    category: str | None = Query(default=None, description="Lọc theo danh mục")
):
    return {"skip": skip, "limit": limit, "category": category}
```

### 3.3. Request Body (Dữ liệu JSON gửi lên qua `POST` / `PUT` / `PATCH`)
Dùng Pydantic `BaseModel` để định nghĩa cấu trúc JSON đầu vào.

```python
from pydantic import BaseModel, Field

class ChatRequest(BaseModel):
    prompt: str = Field(..., min_length=1, description="Câu hỏi gửi tới AI")
    temperature: float = Field(default=0.7, ge=0.0, le=2.0)

@app.post("/chat", status_code=200)
async def chat_with_agent(payload: ChatRequest):
    return {
        "received_prompt": payload.prompt,
        "temperature": payload.temperature
    }
```

### 3.4. Headers & Status Codes
```python
from fastapi import Header, HTTPException, status

@app.post("/ingest", status_code=status.HTTP_202_ACCEPTED)
async def ingest_document(
    x_request_id: str | None = Header(default=None, description="ID truy vết request")
):
    if not x_request_id:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Thiếu header X-Request-ID"
        )
    return {"status": "queued", "request_id": x_request_id}
```

---

## 4. Tóm tắt quy tắc chọn loại Input

| Loại Input | Vị trí trong HTTP Request | Khi nào sử dụng? |
| :--- | :--- | :--- |
| **Path Parameter** | `/items/{item_id}` | Định danh duy nhất tài nguyên bắt buộc |
| **Query Parameter** | `/items?limit=10&q=rag` | Phân trang, tìm kiếm, bộ lọc tùy chọn |
| **Request Body** | JSON payload | Tạo mới / cập nhật dữ liệu có cấu trúc phức tạp (prompt, config, user) |
| **Header** | `Authorization`, `X-Request-ID` | Metadata kỹ thuật, Token xác thực, Trace ID |
