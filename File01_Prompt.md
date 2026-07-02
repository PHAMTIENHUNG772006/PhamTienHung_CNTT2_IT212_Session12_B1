# File 01: Tổng hợp Prompt đã sử dụng

## Prompt chính (Master Prompt)

```
Bạn đóng vai một Senior Business Analyst có 10 năm kinh nghiệm trong lĩnh vực FinTech/Ngân hàng số.

Dựa vào bối cảnh sau:

Ngân hàng số ABC Bank đang muốn số hóa hoàn toàn quy trình mở thẻ. Thay vì ra quầy, 
khách hàng có thể mở tài khoản thông qua quy trình eKYC (Electronic Know Your Customer).

Luồng cơ bản:
Khách hàng tải app -> Đăng ký thông tin cơ bản -> Chụp ảnh 2 mặt CCCD -> 
Quét khuôn mặt (Liveness check) -> Hệ thống đối chiếu dữ liệu -> 
Cấp số tài khoản tự động nếu hợp lệ.

Mục tiêu cốt lõi của ngân hàng là "Zero manual operation" – giảm thiểu tối đa 
sự can thiệp của giao dịch viên.

Hãy triển khai với các ràng buộc sau:

### Phần 1 – Phân tích hệ thống:
Yêu cầu AI phân tích và trả về các thành phần:
- Actors (Các tác nhân tham gia hệ thống)
- Business Flow (Luồng nghiệp vụ từng bước)
- Functional Requirements (Yêu cầu chức năng)
- Non-Functional Requirements (Yêu cầu phi chức năng: bảo mật, hiệu năng...)
- Assumptions & Business Rules (Giả định và Quy tắc nghiệp vụ của ngân hàng)

### Phần 2 – Chuyển đổi Artifacts:
Dựa trên phân tích trên, yêu cầu AI sinh ra:
- Danh sách User Story (Theo chuẩn As a... I want to... So that...)
- Danh sách Use Case
- Mã nguồn Java triển khai (nếu có)
```

## Mục đích thiết kế Prompt

| Yếu tố | Mô tả |
|---------|--------|
| **Role-based** | Gán vai Senior BA 10 năm kinh nghiệm FinTech để đảm bảo chất lượng output chuyên sâu |
| **Context-rich** | Cung cấp đầy đủ bối cảnh nghiệp vụ: tên ngân hàng, mục tiêu, luồng cơ bản |
| **Constraint-driven** | Ràng buộc rõ ràng về output format: Actors, Flow, FR, NFR, Assumptions |
| **Artifact generation** | Yêu cầu chuyển đổi phân tích thành User Stories + Use Cases chuẩn |
| **Code deliverable** | Yêu cầu triển khai mã nguồn Java để minh họa thiết kế kỹ thuật |

## Kỹ thuật Prompt Engineering đã áp dụng

1. **Persona Pattern**: Gán vai chuyên gia BA FinTech
2. **Structured Output**: Yêu cầu output theo format cụ thể (Actors, Flow, FR, NFR...)
3. **Chain-of-Thought**: Phân tích trước → Sinh artifacts sau (2 phase)
4. **Constraint Specification**: Ràng buộc rõ ràng về tiêu chuẩn (User Story format, Use Case template)
5. **Domain Anchoring**: Gắn chặt context vào domain FinTech/Banking để tăng tính chính xác
