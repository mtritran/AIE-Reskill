# Day 03: Software Architecture in Python (Unit 2)

> **Unit 2: Software Architecture in Python**  
> **Target Outcome (LO2):** Phân tích và lựa chọn các kiến trúc hệ thống (Event-Driven vs Sync, DI/IoC, Stream vs Batch) với các đánh giá rủi ro, khả năng bảo trì và khả năng mở rộng trong môi trường Python và AI Agent.

---

## Mục lục bài học Day 3

| Bài | Tên tài liệu | Trọng tâm kiến thức |
| :---: | :--- | :--- |
| **01** | [01-event-driven-architecture.md](file:///D:/Study%20&%20Learning/AIE-Reskill/day-03/01-event-driven-architecture.md) | Kiến trúc hướng sự kiện (EDA), so sánh với Request-Response đồng bộ, decoupling hệ thống AI |
| **02** | [02-introduction-apache-kafka.md](file:///D:/Study%20&%20Learning/AIE-Reskill/day-03/02-introduction-apache-kafka.md) | Tổng quan Apache Kafka: Broker, Topic, Partition, Consumer Group, Stream vs Batch processing |
| **03** | [03-apache-kafka-python.md](file:///D:/Study%20&%20Learning/AIE-Reskill/day-03/03-apache-kafka-python.md) | Thực hành Kafka với Python (`confluent-kafka`): Xây dựng Producer & Consumer cho AI Ingestion Queue |
| **04** | [04-dependency-injection-ioc.md](file:///D:/Study%20&%20Learning/AIE-Reskill/day-03/04-dependency-injection-ioc.md) | Dependency Injection & Inversion of Control: Thiết kế module linh hoạt, hoán đổi LLM Provider / Vector DB |

---

## Kiến trúc tổng thể hệ thống AI Agent hướng sự kiện

```mermaid
graph TD
    User([Người dùng / Web Client]) -->|1. Gửi request| API[FastAPI Gateway]
    API -->|2. Đẩy event: TaskRequested| Kafka[(Event Bus: Apache Kafka)]
    API -.->|3. Phản hồi ngay HTTP 202 Accepted| User
    
    subgraph "Event-Driven Processing Layer"
        Kafka -->|Consumer Group: Agent Workers| W1[Agent Worker 1: LLM Reasoning]
        Kafka -->|Consumer Group: Ingestion| W2[RAG Worker: PDF Chunk & Embed]
        Kafka -->|Consumer Group: Audit| W3[Telemetry Worker: Langfuse Trace]
    end

    W1 -->|Hoàn tất| DB[(State Store: Redis / Postgres)]
    W1 -->|Thông báo kết quả qua WebSocket/SSE| User
```

---

## Deliverables cần đạt được của Day 3 (Theo Syllabus)
- **Architecture Decision Matrix + Design Note:**
  1. So sánh chi tiết Sync Request/Response vs Event-driven Architecture.
  2. Phân tích nguyên lý Dependency Injection (DI) & Inversion of Control (IoC).
  3. So sánh Stream Processing vs Batch Data Processing.
  4. Kiến trúc khuyến nghị cho ứng dụng AI Enterprise.
