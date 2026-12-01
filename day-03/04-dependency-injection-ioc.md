# Chuyên đề: Dependency Injection (DI) & Inversion of Control (IoC) trong Python

> **Mục tiêu cho AI Engineer:**  
> Xây dựng kiến trúc module linh hoạt, tách biệt hoàn toàn giữa tầng nghiệp vụ (Business Logic) và tầng hạ tầng (LLM Provider, Vector Database), giúp dễ dàng hoán đổi mô hình (OpenAI $\leftrightarrow$ Gemini $\leftrightarrow$ Ollama) và hỗ trợ viết Unit Test $0 cost một cách thanh lịch.

---

## Mục lục
1. [Vấn đề của Khớp nối chặt (Tight Coupling)](#1-vấn-đề-của-khớp-nối-chặt-tight-coupling)
2. [Inversion of Control (IoC) & Hollywood Principle](#2-inversion-of-control-ioc--hollywood-principle)
3. [Dependency Injection (DI) là gì? Ba hình thức DI](#3-dependency-injection-di-là-gì-ba-hình-thức-di)
4. [Thiết kế Interface linh hoạt trong Python với `typing.Protocol` / `abc.ABC`](#4-thiết-kế-interface-linh-hoạt-trong-python-với-typingprotocol--abcabc)
5. [Ứng dụng DI trong AI: Hoán đổi LLM Provider không cần sửa code](#5-ứng-dụng-di-trong-ai-hoán-đổi-llm-provider-không-cần-sửa-code)
6. [Dependency Injection trong FastAPI (`Depends`)](#6-dependency-injection-trong-fastapi-depends)

---

## 1. Vấn đề của Khớp nối chặt (Tight Coupling)

### Anti-pattern: Hardcode Dependency trực tiếp bên trong class
```python
import openai

class CustomerSupportAgent:
    def __init__(self):
        # NGUY HIỂM: Khớp nối cứng với OpenAI client bên trong hàm tạo!
        self.client = openai.OpenAI(api_key="sk-...")

    def answer_question(self, question: str) -> str:
        # Nếu muốn đổi sang Google Gemini hoặc DeepSeek chạy local qua Ollama?
        # Bắt buộc phải viết lại code của class CustomerSupportAgent!
        # Không thể viết Unit Test vì mỗi lần test sẽ tốn tiền gọi OpenAI thật!
        response = self.client.chat.completions.create(...)
        return response.choices[0].message.content
```

---

## 2. Inversion of Control (IoC) & Hollywood Principle

- **Truyền thống:** Code của bạn tự chịu trách nhiệm khởi tạo đối tượng phụ thuộc (`self.client = OpenAI()`).
- **Inversion of Control (Đảo ngược quyền điều khiển):** Quyền quyết định khởi tạo dependency được chuyển giao cho **bên ngoài (Caller / Framework)**.
- **Hollywood Principle:** *"Don't call us, we'll call you"* (Đừng tự đi tìm phụ thuộc, bên ngoài sẽ tự tiêm phụ thuộc vào cho bạn).

---

## 3. Dependency Injection (DI) là gì? Ba hình thức DI

**Dependency Injection (Tiêm phụ thuộc)** là kỹ thuật hiện thực hóa nguyên lý IoC, trong đó các đối tượng phụ thuộc được truyền từ bên ngoài vào:
1. **Constructor Injection (Phổ biến nhất):** Truyền qua hàm khởi tạo `__init__()`.
2. **Method Injection:** Truyền trực tiếp vào tham số của hàm cần dùng.
3. **Property/Setter Injection:** Gán qua thuộc tính.

---

## 4. Thiết kế Interface linh hoạt trong Python với `typing.Protocol` / `abc.ABC`

Ta định nghĩa một hợp đồng (Contract) trừu tượng mà mọi dịch vụ LLM đều phải tuân theo:

```python
from abc import ABC, abstractmethod

class LLMService(ABC):
    """Hợp đồng trừu tượng cho mọi nhà cung cấp LLM."""
    
    @abstractmethod
    def generate(self, prompt: str) -> str:
        pass
```

---

## 5. Ứng dụng DI trong AI: Hoán đổi LLM Provider không cần sửa code

### Bước 1: Hiện thực các nhà cung cấp khác nhau theo cùng Interface
```python
class OpenAIService(LLMService):
    def generate(self, prompt: str) -> str:
        return f"[OpenAI GPT-4o] Phản hồi cho: '{prompt}'"

class GeminiService(LLMService):
    def generate(self, prompt: str) -> str:
        return f"[Google Gemini 1.5 Pro] Phản hồi cho: '{prompt}'"

class MockLLMService(LLMService):
    """Dịch vụ giả lập dùng riêng cho Unit Test (chi phí 0đ, tốc độ 0ms)."""
    def generate(self, prompt: str) -> str:
        return "Mocked Answer: Mọi thứ hoạt động bình thường!"
```

### Bước 2: Tách biệt Agent khỏi hạ tầng nhờ Constructor Injection
```python
class CustomerSupportAgent:
    def __init__(self, llm: LLMService):
        # Tiêm dependency vào từ bên ngoài
        self.llm = llm

    def answer_question(self, question: str) -> str:
        # Agent chỉ quan tâm gọi hàm .generate(), không cần biết đang chạy OpenAI hay Gemini!
        return self.llm.generate(question)
```

### Bước 3: Hoán đổi linh hoạt theo nhu cầu
```python
# Môi trường Production dùng OpenAI
prod_agent = CustomerSupportAgent(llm=OpenAIService())
print(prod_agent.answer_question("Làm sao đổi mật khẩu?"))

# Muốn đổi sang Gemini để tiết kiệm chi phí? Chỉ cần đổi 1 dòng bên ngoài!
cheap_agent = CustomerSupportAgent(llm=GeminiService())
print(cheap_agent.answer_question("Làm sao đổi mật khẩu?"))

# Chạy Unit Test kiểm tra logic của Agent mà không tốn tiền API
test_agent = CustomerSupportAgent(llm=MockLLMService())
assert test_agent.answer_question("Test") == "Mocked Answer: Mọi thứ hoạt động bình thường!"
print("[PASS] Test Passed thành công!")
```

---

## 6. Dependency Injection trong FastAPI (`Depends`)

FastAPI tích hợp sẵn cơ chế DI cực kỳ mạnh mẽ thông qua hàm **`Depends()`**:

```python
from fastapi import FastAPI, Depends

app = FastAPI()

# 1. Dependency Provider
def get_llm_service() -> LLMService:
    # Có thể đọc từ biến môi trường để quyết định khởi tạo service nào
    return OpenAIService()

# 2. Endpoint tiêm phụ thuộc
@app.post("/ask")
def ask_ai(question: str, llm: LLMService = Depends(get_llm_service)):
    answer = llm.generate(question)
    return {"question": question, "answer": answer}

# 3. Điểm đắt giá khi viết Test trong FastAPI:
# Cho phép ghi đè (Override) dependency cực kỳ dễ dàng:
# app.dependency_overrides[get_llm_service] = lambda: MockLLMService()
```

---

## 7. Tổng kết

| Nguyên tắc | Ý nghĩa cốt lõi | Giá trị đem lại cho AI Engineer |
| :--- | :--- | :--- |
| **Separation of Concerns** | Tách biệt logic xử lý của Agent và việc gọi API cụ thể | Code sạch, dễ đọc, cấu trúc rõ ràng |
| **Vendor Agnostic** | Không bị phụ thuộc cứng vào bất kỳ nhà cung cấp LLM nào | Dễ dàng chuyển đổi model để tối ưu chi phí & độ trễ |
| **Testability** | Khả năng tiêm các đối tượng Mock vào hàm khởi tạo | Chạy Unit Test nhanh chóng, ổn định, chi phí \$0 |
