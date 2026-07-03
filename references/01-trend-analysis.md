# Giai đoạn 1 — Đọc chart Google Trends & chọn ngách

## 1. Đọc hình dạng đường trend (Interest over time)

Khi người dùng gửi ảnh chart hoặc mô tả dữ liệu, phân loại đường trend vào 1 trong 5 dạng:

| Dạng | Nhận diện | Ý nghĩa cho YouTube |
|------|-----------|---------------------|
| **Breakout/Spike** | Vọt thẳng đứng rồi (thường) rơi nhanh | Fad — chỉ hợp video "ăn theo" đăng trong 24-72h, KHÔNG xây kênh |
| **Rising steady** | Dốc lên đều qua nhiều tháng | Vàng — ngách đang lớn, vào sớm chiếm chỗ |
| **Seasonal** | Đỉnh lặp lại cùng thời điểm mỗi năm (xem khung 5 năm) | Làm content trước đỉnh 4-6 tuần để video kịp được index & đề xuất |
| **Plateau cao** | Đi ngang ở mức cao ổn định | Evergreen — nhu cầu bền nhưng cạnh tranh thường đã đông |
| **Declining** | Dốc xuống kéo dài | Tránh, trừ khi làm góc nhìn mới ("why X died") |

**Luôn kiểm tra 2 khung thời gian**: 12 tháng (động lượng gần) + 5 năm (evergreen hay fad).
Chart 12 tháng đẹp nhưng 5 năm cho thấy đây là đỉnh seasonal → kết luận khác hẳn.

## 2. Khai thác ngoài đường chính

- **So sánh 3-5 từ khóa cùng chart** — Trends là thang tương đối, so sánh mới thấy từ nào thật sự
  lớn. Nếu người dùng chỉ đưa 1 từ khóa, đề nghị thêm 2-4 từ cùng họ để so.
- **Related queries → tab "Rising"** — các query gắn nhãn "Breakout" (+5000%) là mỏ ý tưởng video
  và long-tail keyword chưa ai chiếm. Đây là nguồn chính cho danh sách title ứng viên.
- **Related topics** — mở rộng ngách sang chủ đề lân cận.
- **Geography** — ngách nhắm RPM cao phải có interest mạnh ở US/UK/CA/AU. Trend chỉ hot ở thị
  trường RPM thấp → cảnh báo người dùng.
- **Lọc theo "YouTube Search"** thay vì "Web Search" khi có thể — phản ánh đúng hành vi tìm trên
  YouTube (người dùng chỉnh trong dropdown trên trang Trends).

## 3. Khi không có chart — dùng web search

Nếu người dùng hỏi "trend gì đang hot" mà không kèm dữ liệu:

1. Web search với năm hiện tại: `trending topics <tháng năm hiện tại>`, `google trends breakout
   <ngách người dùng quan tâm>`, `fastest growing youtube niches <năm>`.
2. Tổng hợp 5-8 ứng viên vào bảng, ghi nguồn.
3. Hướng dẫn người dùng tự xác nhận trên trends.google.com (chọn quốc gia mục tiêu, khung 12
   tháng + 5 năm, tab YouTube Search) — hoặc nhờ họ chụp chart gửi lại để đọc chính xác.

## 4. Ma trận chấm điểm ngách (6 tiêu chí, thang 1-5)

Chấm từng ứng viên, tổng ≥22/30 mới đề xuất "xây kênh"; 18-21 = "làm thử vài video"; <18 = bỏ.

| Tiêu chí | 5 điểm khi... |
|----------|----------------|
| **Động lượng trend** | Rising steady ≥6 tháng hoặc seasonal sắp vào mùa |
| **Độ bền (evergreen)** | Khung 5 năm ổn định/tăng, không phải spike một lần |
| **RPM tiềm năng** | Ngách finance/tech/health/business/legal nhắm US-UK |
| **Cạnh tranh trên YouTube** | Search thử trên YouTube: video top cũ >1 năm, chất lượng thấp, hoặc ít kênh chuyên |
| **Khả năng sản xuất bằng AI** | Không cần footage thật/khuôn mặt; ảnh + voiceover + B-roll AI là đủ |
| **Chuỗi nội dung** | Từ related queries rút ra được ≥20 ý tưởng video (format lặp lại được) |

Kiểm tra cạnh tranh: nếu có thể, web search `site:youtube.com <từ khóa>` hoặc `<từ khóa> youtube`
xem đối thủ; đánh giá tuổi video top, sub kênh, tần suất đăng.

## 5. Output chuẩn Giai đoạn 1

```
## PHÂN TÍCH TREND
- Bảng chấm điểm các ứng viên (6 tiêu chí + tổng)
- Loại trend của ứng viên thắng cuộc (fad / seasonal / evergreen-rising / plateau)
- Rủi ro chính + thời điểm nên đăng video đầu

## NGÁCH ĐỀ XUẤT: <tên ngách>
- Vì sao (3 gạch đầu dòng có dẫn chứng dữ liệu)
- Khán giả mục tiêu + thị trường địa lý

## 10 Ý TƯỞNG VIDEO (từ related queries)
1. <title ứng viên — từ khóa trend nằm trong 40 ký tự đầu>
...
→ Đề xuất làm video #N trước, lý do.
```

Chốt với người dùng ngách + ý tưởng được chọn **trước khi** sang Giai đoạn 2.
