# Giai đoạn 3 — Prompt tạo ảnh AI (shot list)

Mọi prompt **bằng tiếng Anh**, kể cả khi trao đổi tiếng Việt.

## 1. Chốt style suffix TRƯỚC — dùng cho toàn bộ video

Style suffix là chuỗi cố định gắn cuối mọi prompt để video đồng bộ thị giác. Chọn theo ngách:

| Ngách | Style suffix mẫu |
|-------|------------------|
| Documentary/history | `, cinematic documentary photography, 35mm film, muted color grade, volumetric light, photorealistic, 16:9` |
| Finance/business | `, sleek editorial illustration, dark navy and gold palette, clean composition, premium magazine style, 16:9` |
| Horror/mystery | `, dark atmospheric cinematic still, low-key lighting, fog, desaturated teal-orange, film grain, 16:9` |
| Science/facts | `, high-detail 3D render, studio lighting, deep blue background, modern infographic aesthetic, 16:9` |
| Nature/relax | `, breathtaking landscape photography, golden hour, ultra-wide, National Geographic style, 16:9` |

Có thể tự thiết kế suffix mới cho ngách khác — nguyên tắc: **1 phong cách + 1 bảng màu + 1 kiểu
ánh sáng + tỉ lệ khung**. Đã chốt thì không đổi giữa video. Short dọc dùng `9:16`.

## 2. Mật độ ảnh

- Long-form ảnh tĩnh + Ken Burns: **1 ảnh / 5-8 giây voiceover** (video 10 phút ≈ 80-120 ảnh).
  Nếu người dùng muốn gọn, cho phép 1 ảnh/10-15s nhưng cảnh báo retention.
- Short: 1 ảnh/beat, ~8-15 ảnh.
- Hỏi người dùng muốn mức nào (Standard 1/8s — Dense 1/5s) trước khi xuất danh sách dài.

## 3. Công thức prompt

```
[SHOT TYPE] of [SUBJECT with cụ thể hoá: tuổi/chất liệu/thời đại] [ACTION/POSE],
[SETTING chi tiết], [MOOD/LIGHTING] + STYLE SUFFIX
```

Shot type xoay vòng để tránh nhàm: wide establishing → medium → close-up → detail/macro →
overhead. Không để 3 ảnh liên tiếp cùng shot type.

**Ví dụ (documentary, chương về sụp đổ ngân hàng):**
- `Wide establishing shot of an imposing 1920s bank building at dusk, empty street, newspapers scattered on wet pavement, ominous storm clouds, cinematic documentary photography, 35mm film, muted color grade, volumetric light, photorealistic, 16:9`
- `Close-up of weathered hands counting worn dollar bills on a wooden desk, single desk lamp, dust particles in light beam, cinematic documentary photography, 35mm film, muted color grade, volumetric light, photorealistic, 16:9`

## 4. Cấm kỵ

- Không mô tả **logo thương hiệu, nhân vật bản quyền, khuôn mặt người thật cụ thể** (nhất là
  người nổi tiếng còn sống). Nhân vật lịch sử đã mất → tả gián tiếp ("a stern 19th-century
  industrialist") thay vì tên riêng khi công cụ chặn.
- Text trong ảnh: các model hay sai chính tả — chỉ yêu cầu text khi dùng Imagen/Flow (xử lý text
  tốt hơn) và ≤4 từ; còn lại để trống chỗ, chèn text bằng CapCut/Canva.
- Tránh prompt mơ hồ ("a nice city") — luôn có chất liệu, thời đại, ánh sáng.

## 5. Output chuẩn Giai đoạn 3

```
### STYLE SUFFIX (cố định)
<chuỗi suffix>

### SHOT LIST
| # | Timestamp | Đoạn script (tóm 5-8 từ) | Shot type | Prompt đầy đủ |
```

Prompt viết đầy đủ từng dòng (đã gắn suffix) để copy thẳng vào Midjourney/Imagen/Flow —
không viết tắt "như trên".
