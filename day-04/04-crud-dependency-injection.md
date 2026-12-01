# Bài 04: CRUD Operations & Dependency Injection (`Depends`)

> **Mục tiêu:** Áp dụng kiến trúc 3 tầng (**Router – Service – Repository**) kết hợp `Depends()` của FastAPI để xây dựng API CRUD hoàn chỉnh, sạch sẽ, dễ bảo trì và dễ viết Unit Test.

---

## 1. Cấu trúc thư mục chuẩn Production

```text
fastapi_app/
├── app/
│   ├── __init__.py
│   ├── main.py              # Khởi tạo FastAPI app, gắn routers
│   ├── database.py          # Engine, SessionLocal, get_db
│   ├── models.py            # SQLAlchemy ORM Models
│   ├── schemas.py           # Pydantic v2 Schemas
│   ├── repositories/
│   │   └── document_repo.py # Tầng truy vấn Database (CRUD thuần)
│   ├── services/
│   │   └── document_svc.py  # Tầng nghiệp vụ (Validation logic, tính toán)
│   └── routers/
│       └── documents.py     # Tầng HTTP Endpoints
└── tests/
    └── test_documents.py
```

---

## 2. Tầng Repository (`repositories/document_repo.py`)

Chỉ làm việc với SQLAlchemy `Session`, không xử lý HTTP exception tại đây.

```python
from sqlalchemy import select
from sqlalchemy.orm import Session
from app.models import Document

class DocumentRepository:
    def __init__(self, db: Session):
        self.db = db

    def create(self, title: str, source: str, raw_content: str) -> Document:
        doc = Document(
            title=title,
            source=source,
            raw_content=raw_content,
            char_count=len(raw_content)
        )
        self.db.add(doc)
        self.db.commit()
        self.db.refresh(doc)
        return doc

    def get_by_id(self, doc_id: int) -> Document | None:
        stmt = select(Document).where(Document.id == doc_id)
        return self.db.scalar(stmt)

    def list_all(self, skip: int = 0, limit: int = 20) -> list[Document]:
        stmt = select(Document).offset(skip).limit(limit)
        return list(self.db.scalars(stmt).all())

    def delete(self, doc: Document) -> None:
        self.db.delete(doc)
        self.db.commit()
```

---

## 3. Tầng Service (`services/document_svc.py`)

Chứa logic nghiệp vụ (ví dụ: kiểm tra trùng lặp, cắt văn bản, ném lỗi nghiệp vụ).

```python
from fastapi import HTTPException, status
from app.models import Document
from app.repositories.document_repo import DocumentRepository
from app.schemas import DocumentCreate, DocumentUpdate

class DocumentService:
    def __init__(self, repo: DocumentRepository):
        self.repo = repo

    def create_document(self, payload: DocumentCreate) -> Document:
        return self.repo.create(
            title=payload.title,
            source=payload.source,
            raw_content=payload.raw_content
        )

    def get_document(self, doc_id: int) -> Document:
        doc = self.repo.get_by_id(doc_id)
        if not doc:
            raise HTTPException(
                status_code=status.HTTP_404_NOT_FOUND,
                detail=f"Document {doc_id} không tồn tại"
            )
        return doc

    def list_documents(self, skip: int, limit: int) -> list[Document]:
        return self.repo.list_all(skip=skip, limit=limit)

    def update_document(self, doc_id: int, payload: DocumentUpdate) -> Document:
        doc = self.get_document(doc_id)
        if payload.title is not None:
            doc.title = payload.title
        self.repo.db.commit()
        self.repo.db.refresh(doc)
        return doc

    def delete_document(self, doc_id: int) -> None:
        doc = self.get_document(doc_id)
        self.repo.delete(doc)
```

---

## 4. Tầng Router & Dependency Injection (`routers/documents.py`)

Chuỗi **Dependency Injection (DI)** hoạt động theo thứ tự tự động:  
`get_db()` $\rightarrow$ `DocumentRepository(db)` $\rightarrow$ `DocumentService(repo)` $\rightarrow$ `Endpoint`.

```python
from typing import Annotated
from fastapi import APIRouter, Depends, Query, status
from sqlalchemy.orm import Session
from app.database import get_db
from app.repositories.document_repo import DocumentRepository
from app.schemas import DocumentCreate, DocumentResponse, DocumentUpdate
from app.services.document_svc import DocumentService

router = APIRouter(prefix="/documents", tags=["Documents"])

# Khai báo Dependency Provider bằng Annotated (chuẩn FastAPI hiện đại)
def get_document_service(db: Annotated[Session, Depends(get_db)]) -> DocumentService:
    repo = DocumentRepository(db)
    return DocumentService(repo)

ServiceDep = Annotated[DocumentService, Depends(get_document_service)]

@router.post("/", response_model=DocumentResponse, status_code=status.HTTP_201_CREATED)
def create_document(payload: DocumentCreate, service: ServiceDep):
    return service.create_document(payload)

@router.get("/", response_model=list[DocumentResponse])
def list_documents(
    service: ServiceDep,
    skip: int = Query(default=0, ge=0),
    limit: int = Query(default=20, ge=1, le=100)
):
    return service.list_documents(skip=skip, limit=limit)

@router.get("/{doc_id}", response_model=DocumentResponse)
def get_document(doc_id: int, service: ServiceDep):
    return service.get_document(doc_id)

@router.patch("/{doc_id}", response_model=DocumentResponse)
def update_document(doc_id: int, payload: DocumentUpdate, service: ServiceDep):
    return service.update_document(doc_id, payload)

@router.delete("/{doc_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_document(doc_id: int, service: ServiceDep):
    service.delete_document(doc_id)
```

---

## 5. Tại sao `Depends()` là "vũ khí" giúp hệ thống dễ Test & Bảo trì?

1. **Tự động quản lý tài nguyên (Lifecycle Management):** `get_db()` dùng `yield`, đảm bảo DB session luôn được đóng sau mỗi request.
2. **Tái sử dụng & Gom nhóm:** Các dependency chung như `CurrentUser`, `DatabaseSession`, `LLMClient` có thể tiêm vào bất kỳ router nào chỉ bằng 1 dòng `Annotated[..., Depends(...)]`.
3. **Dễ dàng viết Unit/Integration Test:** Khi chạy `pytest`, chỉ cần 1 dòng:
   ```python
   app.dependency_overrides[get_db] = override_get_test_db
   ```
   là toàn bộ API tự động chuyển sang chạy trên SQLite In-Memory (`sqlite:///:memory:`) mà không chạm vào DB thật!
