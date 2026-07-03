# Giai đoạn 4 — Prompt tạo video AI + ghi chú dựng

Mọi prompt **bằng tiếng Anh**. Video AI đắt/chậm hơn ảnh nhiều → dùng có chiến lược, không
thay toàn bộ ảnh bằng video.

## 1. Chiến lược phân bổ (tiết kiệm credit)

- **Video AI clip 5-8s** chỉ cho các điểm vàng: hook mở đầu, đầu mỗi chương, khoảnh khắc payoff,
  cảnh kết. Long-form 10 phút ≈ 6-12 clip video là đủ.
- Phần còn lại: ảnh tĩnh (Giai đoạn 3) + Ken Burns zoom/pan 3-8%.
- Short: 3-6 clip video hoặc toàn video nếu ngân sách cho phép.

## 2. Hai chế độ tạo video

**a) Image-to-video (khuyên dùng — giữ đồng bộ style):** lấy ảnh từ shot list Giai đoạn 3 làm
frame đầu, prompt chỉ mô tả **chuyển động**:

```
[MOTION của chủ thể] + [CAMERA MOVEMENT] + [ELEMENT phụ chuyển động], [tốc độ/mood]
```

Ví dụ: `The storm clouds drift slowly across the sky, newspapers flutter along the wet street, slow cinematic push-in toward the bank entrance, ominous and quiet mood`

**b) Text-to-video (khi cần cảnh không có ảnh gốc):**

```
[SHOT TYPE], [SUBJECT + ACTION], [SETTING], [CAMERA MOVEMENT], [LIGHTING/MOOD],
[STYLE khớp style suffix Giai đoạn 3], [duration 5-8s]
```

## 3. Camera movement — chọn 1, đừng trộn

`slow push-in` (tăng căng thẳng) · `pull-back reveal` (mở bối cảnh) · `lateral tracking`
(theo chủ thể) · `orbit` (sản phẩm/vật thể) · `crane up/down` (establishing) · `static with
subject motion` (an toàn nhất, ít lỗi AI nhất).

Quy tắc: chuyển động chậm + đơn giản → ít artifact. Tránh yêu cầu tay/ngón tay cận cảnh,
văn bản, đám đông đông người — các điểm yếu kinh điển của video AI.

## 4. Ghi chú theo công cụ

- **Veo**: ăn prompt điện ảnh dài, hiểu thuật ngữ camera tốt, hỗ trợ audio — ghi rõ "no text,
  no captions" nếu không muốn chữ tự sinh.
- **Kling**: image-to-video mạnh, chuyển động người tự nhiên; giữ prompt motion ngắn gọn.
- **Runway**: nhanh, hợp B-roll khí quyển; camera control chỉnh riêng ngoài prompt.
- Model đổi phiên bản liên tục — thông số (độ dài tối đa, giá) nên web search khi người dùng hỏi
  con số chính xác.

## 5. Ghi chú dựng (giao kèm)

- Cắt cảnh theo nhịp câu voiceover, không cắt giữa câu; clip video AI đặt đúng câu cao trào.
- Caption/subtitle bật mặc định (tăng retention); nhạc nền −20dB so với voice; SFX theo tone.
- Chuyển cảnh: cut thẳng là chính; hạn chế fade/wipe hoa hòe.
- Ảnh tĩnh liền kề nhau đổi hướng Ken Burns (zoom-in ↔ zoom-out) để không bị lặp cảm giác.

## 6. Output chuẩn Giai đoạn 4

```
### VIDEO CLIP LIST
| # | Vị trí (timestamp/chương) | Chế độ (img2vid/text2vid) | Ảnh gốc (shot #) | Prompt đầy đủ | Duration |

### EDITING NOTES
- Nhịp cắt, vị trí SFX/nhạc, caption, chuyển cảnh
```
