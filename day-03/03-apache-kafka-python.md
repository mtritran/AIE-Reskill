# Chuyên đề: Thực hành Apache Kafka trong Python (Hands-on Kafka)

> **Mục tiêu cho AI Engineer:**  
> Cài đặt môi trường Kafka siêu tốc trên Windows qua Docker, sử dụng thư viện chuẩn `confluent-kafka` để xây dựng Producer đẩy tác vụ và Consumer xử lý Ingestion Pipeline ngầm cho AI Agent.

---

## Mục lục
1. [Khởi chạy Kafka nhanh trên Windows qua Docker](#1-khởi-chạy-kafka-nhanh-trên-windows-qua-docker)
2. [Cài đặt thư viện `confluent-kafka`](#2-cài-đặt-thư-viện-confluent-kafka)
3. [Xây dựng Event Producer trong Python](#3-xây-dựng-event-producer-trong-python)
4. [Xây dựng Event Consumer trong Python](#4-xây-dựng-event-consumer-trong-python)
5. [Dự án Thực chiến: Background RAG Ingestion Pipeline](#5-dự-án-thực-chiến-background-rag-ingestion-pipeline)

---

## 1. Khởi chạy Kafka nhanh trên Windows qua Docker

Thay vì cài đặt Java và Kafka cồng kềnh, cách chuẩn nhất hiện nay là dùng **Redpanda** (một công cụ tương thích 100% với giao thức Kafka API, viết bằng C++, chạy trực tiếp không cần ZooKeeper):

Tạo file `docker-compose.yml` trong thư mục dự án:

```yaml
services:
  redpanda:
    image: docker.redpanda.com/redpandadata/redpanda:latest
    container_name: kafka-local
    command:
      - redpanda start
      - --mode dev-container
      - --kafka-addr internal://0.0.0.0:9092,external://0.0.0.0:19092
      - --advertise-kafka-addr internal://redpanda:9092,external://localhost:19092
    ports:
      - "19092:19092"
```

Khởi chạy bằng PowerShell:
```powershell
docker compose up -d
```
> Lúc này Kafka Broker đang lắng nghe tại cổng `localhost:19092`.

---

## 2. Cài đặt thư viện `confluent-kafka`

Thư viện chuẩn công nghiệp được Confluent phát triển, bọc quanh nhân C `librdkafka` với hiệu năng cực cao:

```powershell
# Cài đặt qua uv
uv add confluent-kafka

# Hoặc pip
pip install confluent-kafka
```

---

## 3. Xây dựng Event Producer trong Python

Producer có nhiệm vụ đóng gói payload công việc thành JSON và gửi vào Topic:

```python
import json
from confluent_kafka import Producer

# Cấu hình Producer
conf = {
    'bootstrap.servers': 'localhost:19092',
    'client.id': 'ai-api-producer'
}

producer = Producer(conf)

def delivery_report(err, msg):
    """Callback được gọi khi broker xác nhận đã nhận tin nhắn thành công hay lỗi."""
    if err is not None:
        print(f"[ERROR] Gửi tin nhắn thất bại: {err}")
    else:
        print(f"[OK] Gửi thành công tới topic '{msg.topic()}' [Partition {msg.partition()}] tại offset {msg.offset()}")

def send_task(topic: str, user_id: str, task_data: dict):
    # Chuẩn hóa payload sang chuỗi JSON bytes
    payload = json.dumps(task_data).encode('utf-8')
    key = user_id.encode('utf-8')

    # Gửi tin nhắn bất đồng bộ
    producer.produce(
        topic=topic,
        key=key,
        value=payload,
        callback=delivery_report
    )
    # Xả bộ đệm (flush) để đảm bảo toàn bộ tin nhắn được gửi đi
    producer.flush()

if __name__ == '__main__':
    sample_job = {
        "job_id": "job_001",
        "doc_path": "data/financial_report.pdf",
        "action": "EXTRACT_AND_EMBED"
    }
    send_task("ai-rag-tasks", user_id="user_tri", task_data=sample_job)
```

---

## 4. Xây dựng Event Consumer trong Python

Consumer chạy liên tục trong vòng lặp vô tận (Polling Loop) để lắng nghe sự kiện mới:

```python
import json
import time
from confluent_kafka import Consumer, KafkaError

# Cấu hình Consumer
conf = {
    'bootstrap.servers': 'localhost:19092',
    'group.id': 'rag-worker-group',       # Consumer Group ID
    'auto.offset.reset': 'earliest',      # Đọc từ tin nhắn đầu tiên nếu là consumer mới
    'enable.auto.commit': True            # Tự động commit offset
}

consumer = Consumer(conf)
topic = "ai-rag-tasks"
consumer.subscribe([topic])

print(f"[INFO] Worker đã kích hoạt! Đang lắng nghe topic '{topic}'...")

try:
    while True:
        # Chờ tối đa 1.0 giây để nhận tin nhắn mới
        msg = consumer.poll(timeout=1.0)

        if msg is None:
            continue
        if msg.error():
            if msg.error().code() == KafkaError._PARTITION_EOF:
                continue
            else:
                print(f"Lỗi: {msg.error()}")
                break

        # Giải mã dữ liệu nhận được
        key = msg.key().decode('utf-8') if msg.key() else None
        data = json.loads(msg.value().decode('utf-8'))
        
        print(f"\n[EVENT] Key: {key} | Offset: {msg.offset()}")
        print(f"-> Đang xử lý job: {data['job_id']} cho file '{data['doc_path']}'...")
        
        # Giả lập thời gian bóc tách PDF và tạo Vector Embeddings
        time.sleep(2.0)
        print(f"[OK] Hoàn thành nhúng vector cho job {data['job_id']}!")

except KeyboardInterrupt:
    print("\nĐang dừng Worker an toàn...")
finally:
    # Đóng kết nối an toàn để nhường lại partition cho các worker khác
    consumer.close()
```

---

## 5. Dự án Thực chiến: Background RAG Ingestion Pipeline

Khi áp dụng kết hợp với kiến thức **Day 2 (`pypdf`)**:
1. **API Endpoint (`FastAPI`):** Tiếp nhận file PDF tải lên từ người dùng $\rightarrow$ Lưu file vào storage tạm $\rightarrow$ Bắn một event `{"file_path": "...", "doc_id": "..."}` vào Kafka Topic `rag-ingest` $\rightarrow$ Trả về mã phản hồi `202 Accepted` ngay cho người dùng (chỉ mất ~20ms).
2. **AI Background Worker (`Consumer`):** Lắng nghe từ Topic `rag-ingest` $\rightarrow$ Dùng `pypdf` đọc text $\rightarrow$ Chia nhỏ văn bản $\rightarrow$ Gọi API Embedding $\rightarrow$ Lưu vào Vector Store $\rightarrow$ Ghi log hoàn thành vào Database.
