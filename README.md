# se-media — 쇼츠 에볼브 미디어 저장소

크리스탈 명함(`https://shortsevolve.com/_wip_v2/crystal/`)의 배경 동영상 등 공개 미디어를 보관합니다.
손님이 명함 만들기 창의 **[🎬 동영상 올리기]** 로 고른 동영상은 Cloudflare Worker `se-chatbot-ai` 의 `POST /media/upload` 가 GitHub Contents API 로 이 저장소의 `videos/` 폴더에 올리고, jsDelivr CDN 주소를 돌려줍니다.

- CDN: `https://cdn.jsdelivr.net/gh/shortsevolve/se-media@main/videos/<filename>`
- 원본: `https://raw.githubusercontent.com/shortsevolve/se-media/main/videos/<filename>`
- 허용 형식: mp4 · mov · webm / 최대 20MB / 파일명 `{UTC timestamp}_{6자리 난수}.{ext}`
- 업로드 API: `POST https://se-chatbot-ai.shortsevolve-ai.workers.dev/media/upload` (multipart `file` 또는 raw binary + `x-filename`)
