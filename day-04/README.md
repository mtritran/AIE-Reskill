# Day 04: Back-end Development with FastAPI (Unit 3)

> **Unit 3: Back-end Development with FastAPI**  
> **Target Outcome (LO2):** Thiết kế và xây dựng FastAPI backend service chuẩn production theo kiến trúc phân tầng (**Router – Service – Repository**), tích hợp Pydantic v2 validation, SQLAlchemy ORM và Dependency Injection (`Depends`).

---

## Mục lục bài học Day 4

| Bài | Tên tài liệu | Trọng tâm kiến thức |
| :---: | :--- | :--- |
| **01** | [01-fastapi-foundations-inputs.md](file:///d:/Learning/AIE-Reskill/day-04/01-fastapi-foundations-inputs.md) | Nền tảng FastAPI, ASGI/Uvicorn, Routing, Path/Query/Header/Body inputs & OpenAPI Docs |
| **02** | [02-pydantic-data-modeling.md](file:///d:/Learning/AIE-Reskill/day-04/02-pydantic-data-modeling.md) | Thiết kế Request/Response Schemas với Pydantic v2, validation và `from_attributes=True` |
| **03** | [03-sqlalchemy-database-setup.md](file:///d:/Learning/AIE-Reskill/day-04/03-sqlalchemy-database-setup.md) | Thiết lập CSDL với SQLAlchemy 2.0 ORM, `DeclarativeBase`, `SessionLocal` và vòng đời Session |
| **04** | [04-crud-dependency-injection.md](file:///d:/Learning/AIE-Reskill/day-04/04-crud-dependency-injection.md) | Kiến trúc Router – Service – Repository, CRUD hoàn chỉnh & Dependency Injection (`Depends`) |

---

## Kiến trúc 3 tầng (Router – Service – Repository) trong FastAPI

```mermaid
flowchart LR
    Client([Client / UI]) -->|HTTP Request + JSON| Router[Router Layer<br/>FastAPI Endpoints]
    Router -->|Validated Pydantic Schema| Service[Service Layer<br/>Business & AI Logic]
    Service -->|Domain / ORM Operations| Repo[Repository Layer<br/>SQLAlchemy Queries]
    Repo -->|SQL| DB[(Database<br/>SQLite / PostgreSQL)]
```

- **Router Layer:** Tiếp nhận HTTP request, validate đầu vào qua Pydantic, gọi Service và trả về HTTP status code + Response schema. **Không chứa logic nghiệp vụ hay câu lệnh SQL.**
- **Service Layer:** Xử lý nghiệp vụ (ví dụ: kiểm tra quyền, gọi LLM/RAG, điều phối dữ liệu) và quản lý transaction boundary.
- **Repository Layer:** Chỉ chịu trách nhiệm đọc/ghi dữ liệu với SQLAlchemy ORM.

---

## Deliverables cần đạt được của Day 4 (Theo Syllabus)
- **Service Architecture Diagram + API Design Package:**
  1. Sơ đồ kiến trúc Router – Service – Repository.
  2. Bản nháp API Contract (endpoints, HTTP methods, request/response payload, status codes).
  3. Thiết kế Pydantic Models (tách biệt `Create`, `Update`, `Response`).
  4. Giải thích cơ chế Dependency Injection (`Depends`) cho DB session và Service layer.
