---
name: trend-niche-video-pipeline
description: 'Pipeline 4 giai đoạn: đọc/phân tích chart từ khóa Google Trends để tìm thị trường ngách YouTube → viết kịch bản chuẩn giữ chân người xem → viết prompt tạo ảnh AI → viết prompt tạo video AI chất lượng cao. Dùng skill này khi người dùng: gửi ảnh chụp chart Google Trends nhờ phân tích, hỏi "ngách nào đang trending / đang hot", muốn tìm ngách YouTube dựa trên dữ liệu từ khóa, so sánh nhiều từ khóa xem cái nào tiềm năng, hoặc muốn đi trọn quy trình "từ trend ra video hoàn chỉnh". Cũng trigger với các câu như "phân tích trend", "từ khóa breakout", "keyword đang lên", "chọn đề tài video theo trend", "làm video theo trend", "trend nào làm YouTube được". KHÔNG dùng cho nội dung Bible Explainer (thuộc script/image/thumbnail-bible-explainer). Khi người dùng chỉ hỏi chiến lược kênh chung chung không liên quan trend data, ưu tiên youtube-ai-faceless-channel.'
---

# Trend → Niche → Video Pipeline

Skill này biến **dữ liệu Google Trends** thành **video YouTube hoàn chỉnh** qua 4 giai đoạn.
Mỗi giai đoạn có file tham khảo riêng — **chỉ đọc file của giai đoạn đang làm**.

| Giai đoạn | Việc cần làm | File tham khảo |
|-----------|--------------|----------------|
| 1 | Đọc chart Trends, chấm điểm & chọn ngách | `references/01-trend-analysis.md` |
| 2 | Viết kịch bản chuẩn YouTube (voiceover-ready) | `references/02-script.md` |
| 3 | Viết prompt tạo ảnh AI (shot list) | `references/03-image-prompts.md` |
| 4 | Viết prompt tạo video AI + ghi chú dựng | `references/04-video-prompts.md` |

## Ranh giới với skill khác

- Nội dung **Bible Explainer** → nhường `script-bible-explainer`, `image-bible-explainer`,
  `thumbnail-bible-explainer`.
- Chiến lược kênh faceless tổng quát (monetization, roadmap, Analytics) → `youtube-ai-faceless-channel`.
- Skill này là **đường ống sản xuất theo dữ liệu trend**: điểm vào là chart/từ khóa, điểm ra là
  gói sản xuất video. Hai skill có thể phối hợp: chọn ngách ở đây, chiến lược dài hạn ở skill kia.

## Xác định điểm vào

- Gửi **ảnh chụp chart Google Trends** → Giai đoạn 1: đọc chart trực tiếp từ ảnh.
- Đưa **danh sách từ khóa** cần so sánh → Giai đoạn 1: hướng dẫn tự tra + dùng web search bổ trợ.
- Hỏi **"trend nào đang hot"** không kèm dữ liệu → web search tin tức/trend hiện tại (kèm năm hiện
  tại trong query), tổng hợp thành bảng ứng viên rồi vào Giai đoạn 1.
- Đã có ngách, muốn **kịch bản/ảnh/video** → nhảy thẳng giai đoạn tương ứng.
- Yêu cầu **"trọn gói"** → chạy tuần tự 1→4, chốt ngách với người dùng trước khi viết script.

## Nguyên tắc cốt lõi

1. **Dữ liệu trước, cảm tính sau** — mọi đề xuất ngách phải kèm bằng chứng: hình dạng đường trend,
   related queries breakout, geography. Không phán "ngách này hot" suông.
2. **Trend ≠ ngách** — một từ khóa spike chưa chắc làm kênh được. Luôn chấm qua ma trận 6 tiêu chí
   (Giai đoạn 1) trước khi cam kết.
3. **Phân biệt fad vs evergreen-rising** — fad (meme, scandal) chỉ hợp video "ăn theo" nhanh;
   evergreen-rising mới đáng xây kênh. Nói rõ cho người dùng đang chọn loại nào.
4. **View ngoại ưu tiên** — mặc định nhắm US/UK/CA/AU (RPM cao), script tiếng Anh, trừ khi người
   dùng chỉ định thị trường khác (VD: Việt Nam, Nhật).
5. **Một mạch xuyên suốt** — ngách chọn ở Giai đoạn 1 quyết định tone script, style ảnh, style
   video. Không đổi style giữa chừng; chốt "style suffix" một lần và dùng lại.
6. **Prompt ảnh/video luôn bằng TIẾNG ANH** — kể cả khi trao đổi bằng tiếng Việt.
7. **Google Trends là chỉ số tương đối (0-100)**, không phải volume tuyệt đối — nhắc người dùng
   khi họ hiểu nhầm 100 nghĩa là "nhiều lượt tìm kiếm".

## Output mặc định "trọn gói"

Khi chạy đủ 4 giai đoạn, giao **một file markdown duy nhất** gồm:

1. **Bảng phân tích trend** — chấm điểm ngách, lý do chọn, loại trend (fad/seasonal/evergreen-rising).
2. **Ý tưởng video** — 5-10 title ứng viên từ related queries, chọn 1 để sản xuất.
3. **Script** đầy đủ voiceover-ready (hook → thân → kết + CTA), timestamp ước lượng.
4. **Shot list ảnh** — mỗi đoạn script 1 prompt tiếng Anh + style suffix cố định.
5. **Prompt video** — clip 5-8s cho các cảnh chính (Veo/Kling/Runway) + ghi chú dựng.
6. **SEO gói nhỏ** — title chốt, description 2 dòng đầu chứa từ khóa trend, 10-15 tags.

## Checklist trước khi giao

- [ ] Ngách đã chấm đủ 6 tiêu chí, có ghi loại trend
- [ ] Script: hook ≤3 giây đầu, câu ≤20 từ, word count khớp độ dài (~150 từ/phút)
- [ ] Mọi prompt ảnh/video bằng tiếng Anh, dùng chung style suffix
- [ ] Prompt video ghi rõ duration, camera movement, không mô tả logo/nhân vật bản quyền/người thật
- [ ] Title chứa từ khóa trend trong 40 ký tự đầu
- [ ] Đã nhắc rủi ro nếu ngách là fad (tuổi thọ ngắn)
