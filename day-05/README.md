# Day 05: Authentication, Authorization, Middleware & Testing in FastAPI (Unit 3)

> **Unit 3: Back-end Development with FastAPI**  
> **Target Outcomes (`LO1`, `LO2`):** Bảo vệ FastAPI backend với JWT AuthN/AuthZ (RBAC), cấu hình Middleware (CORS, Request-ID, Structured Logging), xử lý lỗi tập trung và viết bộ kiểm thử tự động (`pytest` + `TestClient` + `dependency_overrides`).

---

## Mục lục bài học Day 5

| Bài | Tên tài liệu | Trọng tâm kiến thức |
| :---: | :--- | :--- |
| **01** | [01-authentication-authorization.md](file:///d:/Learning/AIE-Reskill/day-05/01-authentication-authorization.md) | Password hashing, JWT Access Token, `OAuth2PasswordBearer`, RBAC & Permission-based AuthZ |
| **02** | [02-middleware-error-handling.md](file:///d:/Learning/AIE-Reskill/day-05/02-middleware-error-handling.md) | CORS Middleware, Request-ID tracing, Structured Logging, Centralized Exception Handlers |
| **03** | [03-testing-fastapi-pytest.md](file:///d:/Learning/AIE-Reskill/day-05/03-testing-fastapi-pytest.md) | Integration Testing với `TestClient`, SQLite In-Memory, `dependency_overrides` & Mock Auth/LLM |

---

## Vòng đời Request trong FastAPI Production

```mermaid
flowchart LR
    Client([Client]) --> CORS[CORS Middleware]
    CORS --> ReqID[Request-ID & Logging<br/>Middleware]
    ReqID --> AuthN[AuthN: Verify JWT Token<br/>Depends get_current_user]
    AuthN --> AuthZ[AuthZ: Check Role / Scope<br/>Depends require_role]
    AuthZ --> Route[Router -> Service -> Repo]
    Route -->|Nếu có Exception| Err[Centralized Exception<br/>Handler]
    Err --> Client
    Route -->|Thành công| Client
```

---

## Checklist thực hành Day 5 (Workshop & Hands-on Labs)
1. Cài đặt endpoint `/auth/login` trả về JWT Bearer Token.
2. Bảo vệ endpoint `/documents` bằng `get_current_user`, chỉ cho phép role `admin` xóa tài liệu (`DELETE /documents/{id}`).
3. Gắn `X-Request-ID` và đo thời gian xử lý (`X-Process-Time`) cho mọi response.
4. Viết tối thiểu 4 test cases bằng `pytest` test đầy đủ luồng Auth + CRUD trên SQLite in-memory.
