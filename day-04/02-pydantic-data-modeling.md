# Bài 02: Data Modeling với Pydantic v2 trong FastAPI

> **Mục tiêu:** Thiết kế hệ thống Schema rõ ràng bằng Pydantic v2, tách biệt các tầng dữ liệu (Input vs Output vs Database), và ngăn chặn rò rỉ dữ liệu nhạy cảm.

---

## 1. Nguyên tắc vàng: Tách biệt Schema theo ngữ cảnh

Không bao giờ dùng chung 1 class cho cả tạo mới, cập nhật, trả về và lưu Database. Chuẩn thiết kế gồm 4 lớp:

| Schema | Mục đích | Ví dụ trường dữ liệu |
| :--- | :--- | :--- |
| `Base` | Các trường dùng chung | `title`, `content`, `category` |
| `Create` | Dữ liệu Client gửi lên khi `POST` | Kế thừa `Base` + trường bắt buộc khi tạo |
| `Update` | Dữ liệu Client gửi lên khi `PATCH` | Tất cả các trường đều là `Optional` (`\| None = None`) |
| `Response` | Dữ liệu API trả về cho Client | Kế thừa `Base` + `id`, `created_at` (ẩn các trường nhạy cảm như `hashed_password`) |

---

## 2. Triển khai Schema chuẩn Production (Pydantic v2)

```python
from datetime import datetime
from pydantic import BaseModel, ConfigDict, Field, field_validator

class DocumentBase(BaseModel):
    title: str = Field(..., min_length=3, max_length=200, description="Tiêu đề tài liệu")
    source: str = Field(..., description="Nguồn tài liệu (PDF, Web, Notion)")
    tags: list[str] = Field(default_factory=list)

class DocumentCreate(DocumentBase):
    raw_content: str = Field(..., min_length=10, description="Nội dung thô cần index")

    @field_validator("title")
    @classmethod
    def normalize_title(cls, value: str) -> str:
        return value.strip()

class DocumentUpdate(BaseModel):
    title: str | None = Field(default=None, min_length=3, max_length=200)
    tags: list[str] | None = None

class DocumentResponse(DocumentBase):
    id: int
    char_count: int
    created_at: datetime

    # Cho phép Pydantic đọc dữ liệu trực tiếp từ SQLAlchemy ORM Model
    model_config = ConfigDict(from_attributes=True)
```

> [!IMPORTANT]
> Trong **Pydantic v2**, `orm_mode = True` (cũ ở v1) đã được thay bằng:
> ```python
> model_config = ConfigDict(from_attributes=True)
> ```
> Nhờ cấu hình này, FastAPI có thể nhận trực tiếp một object ORM từ SQLAlchemy và tự động serialize thành JSON theo đúng `DocumentResponse` (lọc bỏ các cột không khai báo trong schema).

---

## 3. Sử dụng `response_model` trong FastAPI Endpoint

Khai báo `response_model` ở decorator của route giúp:
1. **Ép kiểu & lọc dữ liệu đầu ra** (tự động loại bỏ các field dư thừa hoặc nhạy cảm).
2. **Sinh OpenAPI Schema chính xác** trên Swagger UI (`/docs`).

```python
from fastapi import APIRouter, status

router = APIRouter(prefix="/documents", tags=["Documents"])

@router.post("/", response_model=DocumentResponse, status_code=status.HTTP_201_CREATED)
async def create_document(payload: DocumentCreate):
    # Giả sử service trả về object có nhiều trường hơn DocumentResponse
    fake_db_record = {
        "id": 1,
        "title": payload.title,
        "source": payload.source,
        "tags": payload.tags,
        "char_count": len(payload.raw_content),
        "created_at": datetime.now(),
        "internal_secret_hash": "abc-xyz-khong-duoc-lo"  # Sẽ bị tự động lọc bỏ!
    }
    return fake_db_record
```

---

## 4. Chuẩn hóa Error Response (API Contract)

Khi thiết kế API Contract cho hệ thống AI, nên thống nhất cấu trúc phản hồi lỗi:

```python
class ErrorDetail(BaseModel):
    code: str = Field(..., examples=["DOCUMENT_NOT_FOUND"])
    message: str = Field(..., examples=["Không tìm thấy tài liệu với ID yêu cầu"])
```

Khi kết hợp `HTTPException` và `responses={...}` trong decorator:
```python
@router.get(
    "/{doc_id}",
    response_model=DocumentResponse,
    responses={404: {"model": ErrorDetail, "description": "Không tìm thấy tài liệu"}}
)
async def get_document(doc_id: int):
    ...
```
