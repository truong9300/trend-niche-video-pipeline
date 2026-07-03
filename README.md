# trend-niche-video-pipeline

Claude Skill: Google Trends chart → YouTube niche → script → AI image prompts → AI video prompts.

Pipeline 4 giai đoạn biến dữ liệu Google Trends thành gói sản xuất video YouTube hoàn chỉnh:

1. **Trend analysis** — đọc chart, phân loại trend, chấm điểm ngách (ma trận 6 tiêu chí)
2. **Script** — kịch bản voiceover-ready chuẩn retention YouTube
3. **Image prompts** — shot list tiếng Anh + style suffix cố định (Midjourney/Imagen/Flow)
4. **Video prompts** — clip 5-8s cho Veo/Kling/Runway + editing notes

## Cài đặt

**Claude.ai:** Settings → Capabilities → Skills → Upload, chọn file `.skill`
(hoặc nén folder này thành zip, đổi đuôi `.skill`).

**Claude Code:** copy folder này vào `~/.claude/skills/`

## Cấu trúc

```
trend-niche-video-pipeline/
├── SKILL.md                          # Entry point + nguyên tắc cốt lõi
└── references/
    ├── 01-trend-analysis.md          # Đọc chart Trends, chấm điểm ngách
    ├── 02-script.md                  # Kịch bản chuẩn YouTube
    ├── 03-image-prompts.md           # Prompt ảnh AI (shot list)
    └── 04-video-prompts.md           # Prompt video AI + ghi chú dựng
```

## License

MIT
