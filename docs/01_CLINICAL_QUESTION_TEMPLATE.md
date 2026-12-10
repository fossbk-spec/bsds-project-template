# 01. Câu hỏi lâm sàng

> Ví dụ đã điền: [01_CLINICAL_QUESTION_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/01_CLINICAL_QUESTION_TEMPLATE.md)

| Mục đích | Chuyển vấn đề y sinh thành câu hỏi trả lời được |
|---|---|
| Chuẩn đầu ra | CLO1 |
| Hạn | Ý tưởng M1 (tuần 4); hoàn thiện M2 (tuần 8) |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Bối cảnh

**Bối cảnh** (thực trạng y tế hoặc kỹ thuật và khoảng trống tri thức)

Nhồi máu cơ tim (MI) là biến cố tim mạch cấp cần chẩn đoán nhanh; điện tâm đồ (ECG) 12 chuyển đạo là xét nghiệm đầu tay vì rẻ, không xâm lấn và có kết quả ngay. Việc đọc ECG phụ thuộc người đọc, nên có nhiều nghiên cứu xây dựng bộ phát hiện MI tự động, phần lớn bằng học sâu, trên bộ dữ liệu mở PTB-XL (hơn 21 nghìn ECG 12 chuyển đạo, nhãn theo chuẩn SCP-ECG).

Khoảng trống của đề tài: các nghiên cứu thường báo AUC của mô hình ECG mà ít khi đặt cạnh một **mức cơ sở thống kê đơn giản** (chỉ tuổi và giới, vốn đã liên quan chặt với MI) kèm khoảng tin cậy. Không có mức cơ sở này, khó biết phần hiệu năng nào thật sự đến từ tín hiệu ECG. Đề tài ở mức thống kê (không dùng học máy), nhằm xác lập mức cơ sở đó và mô tả chất lượng nhãn MI của PTB-XL.

**Các bên liên quan** (ai hưởng lợi hoặc chịu tác động)

- Bác sĩ tim mạch, cấp cứu: cần biết một bộ phát hiện MI tự động hơn "đoán theo tuổi và giới" bao nhiêu.
- Nhóm phát triển thuật toán ECG: cần mức cơ sở và cách đánh giá có khoảng tin cậy.
- Bệnh nhân: chịu hệ quả của bỏ sót hoặc báo động nhầm MI.
- Nhóm thực hiện và giảng viên học phần: mục đích học tập về suy diễn thống kê và đánh giá xét nghiệm chẩn đoán.

## Câu hỏi

**Quần thể** (đối tượng và tiêu chí chọn, loại)

Các bản ghi ECG 12 chuyển đạo, 10 giây, của bộ PTB-XL v1.0.1 (khoảng 21,8 nghìn ECG của khoảng 18,9 nghìn bệnh nhân; ghi 1989–1996 tại Đức). Chọn: ECG có ít nhất một mã chẩn đoán SCP-ECG, có tuổi hợp lệ (0–120) và giới. Loại: ECG không có mã chẩn đoán (chủ yếu ECG máy tạo nhịp), thiếu hoặc sai tuổi, thiếu giới.

**Can thiệp hoặc phơi nhiễm** (PICO hoặc PECO; phép đo mới nếu là nghiên cứu đo lường)

Phơi nhiễm: tuổi (mỗi 10 năm) và giới. Phép đo được đánh giá: mô hình logistic chỉ gồm tuổi và giới, xem như một xét nghiệm chẩn đoán cơ sở cho nhãn MI.

**So sánh** (nhóm hoặc phương pháp tham chiếu)

Tham chiếu của nhãn: nhãn MI theo siêu lớp của PTB-XL, do bác sĩ đọc ECG (không có xác nhận bằng troponin hay chụp mạch, nên là chuẩn tham chiếu không hoàn hảo). So sánh hiệu năng với một bộ phân loại ngẫu nhiên (AUC = 0,5).

**Kết cục** (biến đo, đơn vị, thời điểm)

Kết cục nhị phân `mi_any` (ECG có hay không có nhãn MI). Các đại lượng: tỷ số chênh (OR) theo tuổi và giới; AUC, độ nhạy, độ đặc hiệu, PPV, NPV của mô hình tuổi–giới trên fold 10 của PTB-XL.

**Câu hỏi nghiên cứu** (một câu hỏi chính)

Trong PTB-XL, tuổi và giới liên quan thế nào đến việc ECG mang nhãn MI, và một mô hình chỉ dùng tuổi và giới phân biệt ECG có nhãn MI với ECG không có nhãn MI tốt đến mức nào (AUC, độ nhạy, độ đặc hiệu trên fold kiểm tra), để làm mức cơ sở cho các bộ phát hiện MI dựa trên tín hiệu ECG?

## Giả thuyết và tác động

**Giả thuyết H0 và Ha** (nếu câu hỏi là ước lượng, nêu đại lượng cần ước lượng và ngưỡng chấp nhận)

- H0₁: OR của nhãn MI theo mỗi 10 tuổi (điều chỉnh giới) bằng 1. Ha₁: khác 1 (hai phía).
- H0₂: AUC của mô hình tuổi–giới trên fold 10 bằng 0,5. Ha₂: khác 0,5 (hai phía).
- Đại lượng ước lượng: AUC kèm KTC 95%; ngưỡng chấp nhận về độ chính xác là nửa độ rộng KTC ≤ 0,03. Mức α = 0,05, hiệu chỉnh Holm cho hai kiểm định chính (chi tiết ở docs/05).
- Đây là nghiên cứu quan sát trên nhãn đọc ECG: kết luận chỉ nói về **liên quan**, không nói nhân quả, và không nói về chẩn đoán MI lâm sàng.

**Tác động kỳ vọng** (kết quả giúp cải thiện điều gì, trong giới hạn nào)

Cho một mức cơ sở có khoảng tin cậy, để mọi mô hình ECG sau này trên PTB-XL phải báo mức vượt trội so với "chỉ tuổi và giới". Giới hạn: một bộ dữ liệu, một nước, thập niên 1990, nhãn do đọc ECG, không suy rộng cho quần thể hay thiết bị khác; không dùng để chẩn đoán.

## Tiêu chí đạt

- Câu hỏi có đủ quần thể, phép đo, so sánh, kết cục.
- Giả thuyết hoặc đại lượng ước lượng kiểm tra được.

## Lỗi thường gặp

- Câu hỏi quá rộng.
- Dùng ngôn ngữ nhân quả cho thiết kế quan sát.
