# Chuyên đề: Tổng quan về Apache Kafka trong Hệ thống AI & Xử lý Dữ liệu

> **Mục tiêu cho AI Engineer:**  
> Hiểu rõ cấu trúc bên trong của Apache Kafka (Broker, Topic, Partition, Offset, Consumer Group), sự khác biệt giữa Kafka và Message Queue truyền thống (RabbitMQ), và so sánh giữa Stream Processing vs Batch Processing trong các pipeline dữ liệu của mô hình AI.

---

## Mục lục
1. [Apache Kafka là gì? Tại sao Kafka thống trị thế giới dữ liệu lớn?](#1-apache-kafka-là-gì-tại-sao-kafka-thống-trị-thế-giới-dữ-liệu-lớn)
2. [Các khái niệm cốt lõi trong kiến trúc Kafka](#2-các-khái-niệm-cốt-lõi-trong-kiến-trúc-kafka)
3. [Cơ chế Scale của Consumer Group & Partition](#3-cơ-chế-scale-của-consumer-group--partition)
4. [So sánh: Apache Kafka vs RabbitMQ (Message Broker truyền thống)](#4-so-sánh-apache-kafka-vs-rabbitmq-message-broker-truyền-thống)
5. [So sánh: Stream Processing vs Batch Processing trong AI](#5-so-sánh-stream-processing-vs-batch-processing-trong-ai)
6. [Tóm tắt & Ứng dụng trong LLMOps](#6-tóm-tắt--ứng-dụng-trong-llmops)

---

## 1. Apache Kafka là gì? Tại sao Kafka thống trị thế giới dữ liệu lớn?

**Apache Kafka** ban đầu được LinkedIn phát triển và sau đó chuyển thành dự án mã nguồn mở của Apache. Khác với các hàng đợi tin nhắn (Message Queue) thông thường, Kafka là một **Distributed Event Streaming Platform** (Nền tảng luồng sự kiện phân tán) hoạt động như một **cuốn nhật ký ghi tuần tự (Distributed Append-Only Commit Log)**.

### Đặc tính vượt trội:
- **Thông lượng cực đại (High Throughput):** Xử lý hàng triệu sự kiện/giây nhờ kỹ thuật Zero-Copy và ghi đĩa tuần tự (Sequential I/O).
- **Lưu trữ bền vững (Persistence & Replayability):** Tin nhắn được lưu trên đĩa cứng theo thời gian cấu hình (ví dụ 7 ngày, 30 ngày) kể cả khi đã được đọc xong $\rightarrow$ Cho phép Consumer "tua lại" (Replay) dữ liệu để chạy lại mô hình AI khi cần.
- **Khả năng chịu lỗi cao (Fault Tolerance):** Tự động sao chép (Replication) dữ liệu qua nhiều máy chủ (Brokers).

---

## 2. Các khái niệm cốt lõi trong kiến trúc Kafka

```mermaid
graph TD
    subgraph "Kafka Cluster"
        subgraph "Topic: ai-agent-tasks"
            P0[Partition 0: Msg 0 | Msg 1 | Msg 2 ...]
            P1[Partition 1: Msg 0 | Msg 1 | Msg 2 ...]
            P2[Partition 2: Msg 0 | Msg 1 | Msg 2 ...]
        end
    end

    Producer[AI API Producer] -->|Key='user_123'| P0
    Producer -->|Key='user_456'| P1
    Producer -->|Key='user_789'| P2

    P0 --> C1[Consumer 1 - Worker LLM]
    P1 --> C2[Consumer 2 - Worker LLM]
    P2 --> C3[Consumer 3 - Worker LLM]
```

1. **Event / Record:** Đơn vị dữ liệu nhỏ nhất, gồm: `Key`, `Value` (thường là JSON hoặc Protobuf/Avro), `Timestamp`, và `Headers`.
2. **Topic (Chủ đề):** Một danh mục để phân loại sự kiện (ví dụ: `rag-documents`, `llm-token-metrics`, `agent-audit-logs`).
3. **Partition (Phân vùng):** Một Topic được chia nhỏ thành nhiều Partition đặt trên các máy chủ khác nhau để chia tải (Load Balancing) và tăng tốc độ đọc/ghi.
4. **Offset:** Một số nguyên tăng dần biểu thị vị trí duy nhất của từng tin nhắn trong một Partition. Consumer dựa vào Offset để biết mình đã đọc đến đâu.
5. **Producer:** Ứng dụng đẩy dữ liệu vào Topic của Kafka.
6. **Consumer:** Ứng dụng đọc và xử lý dữ liệu từ Topic.

---

## 3. Cơ chế Scale của Consumer Group & Partition

Đây là cơ chế quan trọng nhất cần nắm khi thiết kế hệ thống AI phân tán:
- **Consumer Group:** Một nhóm các Consumer cùng chia nhau đọc dữ liệu từ một Topic.
- **Quy tắc vàng:** **Mỗi Partition chỉ được đọc bởi duy nhất 1 Consumer trong cùng một Consumer Group tại một thời điểm.**

> [!NOTE]
> - Nếu Topic có **4 Partitions** và Consumer Group có **2 Workers** $\rightarrow$ Mỗi Worker xử lý 2 Partitions.
> - Nếu tăng lên **4 Workers** $\rightarrow$ Mỗi Worker xử lý đúng 1 Partition (Tối ưu nhất).
> - Nếu tăng lên **6 Workers** $\rightarrow$ 2 Worker sẽ bị "ngồi chơi" (Idle) vì số lượng Consumer tối đa chỉ bằng số lượng Partition.

---

## 4. So sánh: Apache Kafka vs RabbitMQ (Message Broker truyền thống)

| Tiêu chí | Apache Kafka | RabbitMQ |
| :--- | :--- | :--- |
| **Bản chất** | Distributed Append-Only Log (Nhật ký phân tán) | Smart Broker / Dumb Consumer (Hàng đợi tin nhắn) |
| **Xóa tin nhắn sau khi đọc?** | **Không** (Lưu trên đĩa theo thời gian TTL, đọc xong vẫn còn) | **Có** (Xóa ngay sau khi Consumer xác nhận ACK) |
| **Khả năng tua lại (Replay)** | **Rất tốt** (Chỉ cần reset Offset về quá khứ để chạy lại) | Khó hoặc không thể (Phải gửi lại tin nhắn mới) |
| **Thứ tự tin nhắn** | Đảm bảo tuần tự tuyệt đối **trên từng Partition** | Tuần tự cơ bản trong hàng đợi đơn |
| **Mục đích phù hợp** | Stream dữ liệu lớn, telemetry, audit logs, RAG ingestion pipeline | Tác vụ phức tạp cần routing động, task queue vừa và nhỏ |

---

## 5. So sánh: Stream Processing vs Batch Processing trong AI

Trong xây dựng ứng dụng AI, việc lựa chọn giữa **Xử lý dòng (Stream)** hay **Xử lý lô (Batch)** quyết định trực tiếp đến chi phí hạ tầng và trải nghiệm người dùng:

```mermaid
graph LR
    subgraph "Batch Processing"
        B1[Tập hợp 10,000 file PDF] --> B2[Chạy định kỳ nửa đêm 00:00] --> B3[Vector DB Cập nhật sau 4 tiếng]
    end

    subgraph "Stream Processing"
        S1[1 file PDF tải lên] --> S2[Kafka Topic: pdf-stream] --> S3[Worker xử lý ngay trong 3 giây]
    end
```

| Tiêu chí | Batch Processing (Xử lý theo lô) | Stream Processing (Xử lý theo dòng) |
| :--- | :--- | :--- |
| **Phạm vi dữ liệu** | Dữ liệu hữu hạn (Bounded Data) đã gom đủ số lượng | Dữ liệu vô hạn (Unbounded Data) đến liên tục |
| **Độ trễ (Latency)** | Cao (Vài phút đến vài giờ, thường chạy định kỳ ban đêm) | Cực thấp (Vài phần trăm giây đến vài giây) |
| **Tối ưu chi phí LLM** | Rất cao (Có thể tận dụng OpenAI Batch API để giảm 50% chi phí) | Chi phí chuẩn theo từng lệnh gọi API thời gian thực |
| **Ứng dụng trong AI** | - Đánh giá định kỳ 10,000 test case (Evals)<br>- Cập nhật toàn bộ Knowledge Base hàng tuần | - Trò chuyện Agent thời gian thực<br>- Ingest tài liệu tức thì khi user tải lên<br>- Phát hiện vi phạm an toàn / prompt injection |

---

## 6. Tóm tắt & Ứng dụng trong LLMOps

Trong kiến trúc LLMOps hiện đại:
1. **RAG Pipeline:** Dùng Kafka làm bộ đệm tiếp nhận hàng chục nghìn tài liệu nội bộ, điều phối các worker bóc tách PDF, sinh embedding và đẩy vào Vector DB mà không làm nghẽn API chính.
2. **Telemetry & Audit Stream:** Mọi câu hỏi, câu trả lời, số token tiêu thụ và độ trễ được đẩy vào Kafka Topic `llm-traces`, từ đó các consumer lưu trữ vào ClickHouse hoặc gửi sang nền tảng giám sát (Langfuse / Phoenix) hoàn toàn bất đồng bộ.
