# Bài 02: Middleware & Centralized Error Handling trong FastAPI

> **Mục tiêu:** Thiết lập các lớp Middleware thiết yếu cho production (CORS, Request-ID tracing, Structured Logging, Latency tracking) và cơ chế bắt lỗi tập trung để API luôn trả về format nhất quán.

---

## 1. Middleware hoạt động như thế nào?

Middleware là lớp bọc quanh **mọi HTTP Request và Response** đi vào ứng dụng:
1. Chạy code **trước** khi request chạm tới Router/Endpoint (ví dụ: tạo `request_id`, bấm giờ).
2. Chuyển tiếp request cho tầng trong qua `await call_next(request)`.
3. Chạy code **sau** khi nhận được response (ví dụ: ghi log status code, gắn header `X-Process-Time`).

```mermaid
flowchart LR
    Req[HTTP Request] --> MW1[1. Pre-processing<br/>Gắn Request-ID & Start Timer]
    MW1 --> App[FastAPI Endpoint]
    App --> MW2[2. Post-processing<br/>Log Latency & Gắn Header]
    MW2 --> Res[HTTP Response]
```

---

## 2. Cấu hình CORS Middleware

Bắt buộc phải có khi Frontend (React / Next.js chạy ở `http://localhost:3000`) gọi sang FastAPI Backend (`http://localhost:8000`):

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],  # Trong production, chỉ định rõ domain frontend!
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## 3. Request-ID & Structured Logging Middleware

Trong hệ thống AI có nhiều bước (FastAPI $\rightarrow$ RAG $\rightarrow$ LLM $\rightarrow$ Tool), việc gắn một **`X-Request-ID`** duy nhất giúp bạn lần theo toàn bộ log của một phiên xử lý khi có sự cố:

```python
import logging
import time
import uuid
from fastapi import Request

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(message)s"
)
logger = logging.getLogger("api_gateway")

@app.middleware("http")
async def request_tracing_middleware(request: Request, call_next):
    # Lấy Request-ID từ client gửi lên hoặc tự sinh mới
    request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
    request.state.request_id = request_id

    start_time = time.perf_counter()
    response = await call_next(request)
    duration_ms = (time.perf_counter() - start_time) * 1000

    # Ghi log có cấu trúc rõ ràng
    logger.info(
        f"request_id={request_id} method={request.method} "
        f"path={request.url.path} status={response.status_code} "
        f"duration_ms={duration_ms:.2f}"
    )

    # Trả Request-ID và thời gian xử lý về cho Client
    response.headers["X-Request-ID"] = request_id
    response.headers["X-Process-Time-Ms"] = f"{duration_ms:.2f}"
    return response
```

---

## 4. Centralized Error Handling (Xử lý lỗi tập trung)

Thay vì viết `try ... except` lặp đi lặp lại trong mọi Router, ta định nghĩa Domain Exception riêng và đăng ký `@app.exception_handler`:

```python
from fastapi import Request, status
from fastapi.responses import JSONResponse

class DomainError(Exception):
    """Lỗi nghiệp vụ chuẩn của hệ thống."""
    def __init__(self, code: str, message: str, status_code: int = 400):
        self.code = code
        self.message = message
        self.status_code = status_code

@app.exception_handler(DomainError)
async def domain_error_handler(request: Request, exc: DomainError):
    request_id = getattr(request.state, "request_id", "unknown")
    return JSONResponse(
        status_code=exc.status_code,
        content={
            "error": {
                "code": exc.code,
                "message": exc.message,
                "request_id": request_id
            }
        }
    )

# Bắt các lỗi hệ thống không lường trước (500) để không lộ stack trace ra ngoài!
@app.exception_handler(Exception)
async def unhandled_exception_handler(request: Request, exc: Exception):
    request_id = getattr(request.state, "request_id", "unknown")
    logger.exception(f"Unhandled error | request_id={request_id}")
    return JSONResponse(
        status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
        content={
            "error": {
                "code": "INTERNAL_SERVER_ERROR",
                "message": "Hệ thống gặp sự cố, vui lòng thử lại sau.",
                "request_id": request_id
            }
        }
    )
```

> [!WARNING]
> **Bảo mật API:** Không bao giờ trả raw stack trace (`str(exc)`) của Python ra HTTP response trong môi trường production vì có thể làm lộ cấu trúc database, đường dẫn file hoặc thông tin cấu hình nội bộ.
