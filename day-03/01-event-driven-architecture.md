# Chuyên đề: Kiến trúc Hướng Sự kiện (Event-Driven Architecture - EDA) trong Python & AI

> **Mục tiêu cho AI Engineer:**  
> Làm chủ nguyên lý kiến trúc hướng sự kiện (Event-Driven Architecture) để giải quyết bài toán xử lý tác vụ LLM tốn nhiều thời gian (vài chục giây), giảm phụ thuộc (decoupling) giữa các thành phần, và xây dựng hệ thống AI mở rộng cao.

---

## Mục lục
1. [Bản chất của Event-Driven Architecture (EDA)](#1-bản-chất-của-event-driven-architecture-eda)
2. [So sánh: Synchronous (Request-Response) vs Asynchronous (Event-Driven)](#2-so-sánh-synchronous-request-response-vs-asynchronous-event-driven)
3. [Ba thành phần cốt lõi của hệ thống EDA](#3-ba-thành-phần-cốt-lõi-của-hệ-thống-eda)
4. [Mô hình In-Process Event trong Python (`asyncio.Queue`)](#4-mô-hình-in-process-event-trong-python-asyncioqueue)
5. [Ứng dụng EDA trong Hệ thống AI Agent & RAG](#5-ứng-dụng-eda-trong-hệ-thống-ai-agent--rag)
6. [Đánh giá Trade-offs (Ưu - Nhược điểm & Rủi ro)](#6-đánh-giá-trade-offs-ưu---nhược-điểm--rủi-ro)

---

## 1. Bản chất của Event-Driven Architecture (EDA)

Trong kiến trúc truyền thống, thành phần A trực tiếp gọi hàm hoặc API của thành phần B và chờ phản hồi (Point-to-Point Coupling).  
Trong **Event-Driven Architecture (EDA)**:
- **Event (Sự kiện):** Là một bản ghi bất biến (immutable) về một điều gì đó **đã xảy ra** trong quá khứ (ví dụ: `DocumentUploaded`, `PromptSubmitted`, `ToolExecuted`).
- **Producer (Người phát sự kiện):** Chỉ việc phát ra sự kiện lên kênh trung gian (Event Broker) mà **không cần biết ai sẽ nhận hay xử lý nó khi nào**.
- **Consumer (Người nhận sự kiện):** Đăng ký lắng nghe các loại sự kiện mà nó quan tâm và tự động kích hoạt logic xử lý.

```mermaid
graph LR
    P[Event Producer: Web App] -->|Phát event: FileUploaded| B[Event Broker / Message Bus]
    B -->|Tiêu thụ event| C1[Consumer 1: OCR & Text Extractor]
    B -->|Tiêu thụ event| C2[Consumer 2: Audit Logger]
    B -->|Tiêu thụ event| C3[Consumer 3: Email Notification]
```

---

## 2. So sánh: Synchronous (Request-Response) vs Asynchronous (Event-Driven)

| Tiêu chí | Request-Response (Đồng bộ) | Event-Driven (Bất đồng bộ) |
| :--- | :--- | :--- |
| **Khớp nối (Coupling)** | Khớp nối chặt (Tight coupling) – Bên gọi phải biết địa chỉ bên nhận | Khớp nối lỏng (Loose coupling) – Hai bên hoàn toàn độc lập |
| **Thời gian phản hồi User** | Lâu (bằng tổng thời gian tất cả các bước) | Cực nhanh (User nhận phản hồi "Đã tiếp nhận" ngay) |
| **Xử lý khi lỗi** | Lỗi một mắt xích làm sập toàn bộ request | Độc lập; event được lưu lại để retry sau |
| **Khả năng mở rộng (Scale)** | Bị thắt nút cổ chai (Bottleneck) ở bước chậm nhất | Dễ dàng scale riêng lẻ số lượng Consumer cho task nặng |
| **Độ phức tạp** | Đơn giản, dễ debug theo vết code tuần tự | Phức tạp hơn, cần cơ chế tracing phân tán (Correlation ID) |

---

## 3. Ba thành phần cốt lõi của hệ thống EDA

1. **Event Producers:** Nơi phát sinh sự kiện (User action trên UI, Webhook từ GitHub/Stripe, Cảm biến IoT).
2. **Event Router / Message Broker:** Hệ thống trung chuyển lưu trữ và phân phối sự kiện (Kafka, RabbitMQ, Redis Streams, AWS SQS/SNS).
3. **Event Consumers:** Các dịch vụ nền xử lý nghiệp vụ (LLM Agent worker, RAG indexing service, Notification service).

---

## 4. Mô hình In-Process Event trong Python (`asyncio.Queue`)

Khi chưa cần đến hệ thống phân tán phức tạp như Kafka, bạn hoàn toàn có thể triển khai kiến trúc Event-Driven gọn gàng bên trong 1 ứng dụng Python bằng **`asyncio.Queue`**:

```python
import asyncio
import time
from dataclasses import dataclass

@dataclass
class AgentEvent:
    event_type: str
    payload: dict
    timestamp: float = time.time()

# Hàng đợi trung tâm điều phối sự kiện
event_bus: asyncio.Queue[AgentEvent] = asyncio.Queue()

# Producer: Nhận prompt từ người dùng và đẩy vào hàng đợi
async def api_producer():
    for i in range(3):
        await asyncio.sleep(0.5)
        event = AgentEvent(
            event_type="PROMPT_RECEIVED",
            payload={"task_id": f"task_{i}", "prompt": f"Viết báo cáo tài chính {i}"}
        )
        print(f"📤 [API Producer] Đã đẩy event: {event.payload['task_id']}")
        await event_bus.put(event)

# Consumer: Xử lý sự kiện chạy ngầm (Background Worker)
async def agent_consumer(worker_id: int):
    while True:
        event = await event_bus.get()
        print(f"⚙️ [Worker {worker_id}] Đang xử lý {event.event_type} cho {event.payload['task_id']}...")
        
        # Giả lập thời gian suy luận của LLM (2 giây)
        await asyncio.sleep(2.0)
        
        print(f"✅ [Worker {worker_id}] Hoàn thành {event.payload['task_id']}")
        event_bus.task_done()

async def main():
    # Khởi tạo 2 worker xử lý song song
    workers = [asyncio.create_task(agent_consumer(i)) for i in range(1, 3)]
    
    # Chạy producer
    await api_producer()
    
    # Đợi tất cả event trong bus được xử lý xong
    await event_bus.join()
    
    # Hủy worker khi hoàn tất
    for w in workers:
        w.cancel()

if __name__ == "__main__":
    asyncio.run(main())
```

---

## 5. Ứng dụng EDA trong Hệ thống AI Agent & RAG

Tại sao hầu hết các hệ thống AI Enterprise (như Perplexity, ChatGPT, Copilot Workspace) đều dùng EDA?

1. **Non-blocking User Experience:**
   - Người dùng bấm "Tải lên 50 file PDF báo cáo tài chính".
   - Nếu chạy Sync: Trình duyệt phải chờ 5 phút $\rightarrow$ Hết timeout (HTTP 504 Gateway Timeout).
   - Nếu chạy EDA: Hệ thống trả về `HTTP 202 Accepted` kèm `job_id` trong 50ms. Các worker bóc tách PDF và nhúng Vector chạy ngầm dưới nền.
2. **Độc lập hóa các tác vụ phụ (Side Effects):**
   - Khi Agent sinh câu trả lời, cần: (1) Lưu vào CSDL chat, (2) Gửi log sang Langfuse để theo dõi chi phí token, (3) Kiểm tra vi phạm bảo mật (Guardrails).
   - EDA cho phép 3 tác vụ này chạy đồng thời dưới dạng 3 Consumer riêng biệt mà không làm chậm câu trả lời của Agent tới người dùng.

---

## 6. Đánh giá Trade-offs (Ưu - Nhược điểm & Rủi ro)

| Lợi thế (Pros) | Thách thức & Rủi ro (Cons / Risks) |
| :--- | :--- |
| **High Scalability:** Mở rộng linh hoạt từng worker | **Eventual Consistency:** Dữ liệu có độ trễ nhất định để đồng bộ |
| **Fault Isolation:** Một worker chết không ảnh hưởng toàn hệ thống | **Debugging khó khăn:** Khó lần theo vết lỗi nếu thiếu Request/Trace ID |
| **Plug-and-Play:** Thêm tính năng mới chỉ cần cắm thêm Consumer | **Rủi ro trùng lặp tin nhắn:** Cần xử lý cơ chế Idempotency |
