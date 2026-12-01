# Bài 03: Database Setup với SQLAlchemy 2.0 ORM

> **Mục tiêu:** Thiết lập kết nối CSDL quan hệ (SQLite cho local / PostgreSQL cho production) bằng SQLAlchemy 2.0 theo cú pháp typed hiện đại (`DeclarativeBase`, `Mapped`, `mapped_column`), và quản lý vòng đời `Session` an toàn.

---

## 1. Cài đặt SQLAlchemy

```powershell
uv add sqlalchemy
```
*(Nếu dùng PostgreSQL trong production, cài thêm driver `psycopg[binary]` hoặc `asyncpg` cho async).*

---

## 2. Cấu hình Engine, SessionLocal & Base (`database.py`)

```python
# app/database.py
from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, sessionmaker

# Dùng SQLite cho môi trường học tập & local dev
DATABASE_URL = "sqlite:///./ai_assistant.db"

engine = create_engine(
    DATABASE_URL,
    # Tham số bắt buộc riêng cho SQLite khi chạy đa luồng trong FastAPI
    connect_args={"check_same_thread": False},
    echo=False  # Đổi thành True nếu muốn in toàn bộ câu lệnh SQL ra console để debug
)

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

class Base(DeclarativeBase):
    """Lớp cơ sở cho toàn bộ ORM Models."""
    pass

def get_db():
    """Dependency cung cấp DB Session cho mỗi HTTP Request và tự đóng khi xong."""
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

---

## 3. Định nghĩa ORM Models theo chuẩn SQLAlchemy 2.0 (`models.py`)

Cú pháp SQLAlchemy 2.0 kết hợp `Mapped` và `mapped_column` giúp IDE (VS Code / Pyright) bắt lỗi kiểu dữ liệu ngay lúc viết code:

```python
# app/models.py
from datetime import datetime, timezone
from sqlalchemy import DateTime, ForeignKey, Integer, String, Text
from sqlalchemy.orm import Mapped, mapped_column, relationship
from app.database import Base

class Document(Base):
    __tablename__ = "documents"

    id: Mapped[int] = mapped_column(Integer, primary_key=True, index=True)
    title: Mapped[str] = mapped_column(String(200), nullable=False)
    source: Mapped[str] = mapped_column(String(50), nullable=False)
    raw_content: Mapped[str] = mapped_column(Text, nullable=False)
    char_count: Mapped[int] = mapped_column(Integer, nullable=False)
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        default=lambda: datetime.now(timezone.utc)
    )

    # Quan hệ 1-nhiều với bảng DocumentChunk
    chunks: Mapped[list["DocumentChunk"]] = relationship(
        back_populates="document",
        cascade="all, delete-orphan"
    )

class DocumentChunk(Base):
    __tablename__ = "document_chunks"

    id: Mapped[int] = mapped_column(Integer, primary_key=True, index=True)
    document_id: Mapped[int] = mapped_column(ForeignKey("documents.id"), nullable=False)
    chunk_index: Mapped[int] = mapped_column(Integer, nullable=False)
    content: Mapped[str] = mapped_column(Text, nullable=False)

    document: Mapped["Document"] = relationship(back_populates="chunks")
```

---

## 4. Khởi tạo bảng & Lưu ý Transaction

Tạo bảng khi ứng dụng khởi động (trong dự án lớn sẽ dùng công cụ migration như **Alembic**):

```python
from app.database import Base, engine
from app import models  # Import để Base nhận diện được các bảng

Base.metadata.create_all(bind=engine)
```

### Quy tắc quản lý Session & Transaction:
1. **1 Request = 1 Session:** Không bao giờ dùng 1 biến `db` toàn cục (global) cho mọi request.
2. **Luôn `try ... finally: db.close()`:** Nhờ `yield db` trong `get_db()`, kể cả khi API bị văng lỗi `500`, kết nối DB vẫn được trả về pool an toàn, tránh rò rỉ connection (connection leak).
3. **`commit()` vs `refresh()`:** Sau khi `db.add(obj)` và `db.commit()`, gọi `db.refresh(obj)` để lấy lại `id` và `created_at` do database tự sinh.
