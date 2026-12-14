**🇬🇧 English** · [🇷🇺 Русский](README.ru.md)

# AI Creative Prompt Pack — template

[![Release](https://img.shields.io/github/v/release/DARKblydr/prompt-pack-template)](https://github.com/DARKblydr/prompt-pack-template/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-00e5ff)](LICENSE)
![AI Creative Pipeline](assets/banner-3.jpg)

A structured, model-agnostic template for turning a product description into a pack of short-form ad prompts (TikTok / Reels / Shorts).

It defines the JSON contract we use in the desktop tool **AI Creative Pipeline** (Windows): 5+ concepts, hooks, second-by-second scripts, on-screen text, CTA, RU + EN prompts, banner prompts, plus a deterministic quality score.

- Landing: http://5.42.107.104:8097/
- Telegram bot (7-day key): https://t.me/prostoBrut_bot

## Why a schema

Free-form prompting gives you pretty shots that don't sell. The template forces:
- one idea per 10-second clip;
- a hook in the first 1.5 seconds;
- 9:16, sound described even for silent viewing;
- explicit negative block (no text artifacts, no distorted faces, no morphing);
- an English paragraph that can be pasted into a video model as-is.

## Quick start

1. Copy `template.md`.
2. Fill `product`, `audience`, `brand`, `platform`.
3. Send as a system prompt + JSON payload to any LLM.
4. Validate the answer against the schema in `template.md` (required keys, hook ≤ 5 words, 80–150 words per video prompt).

## Example output (one concept)

```json
{
  "id": "V1",
  "название_концепции": "Маленькая кухня — большая проблема",
  "угол": "боль",
  "хук_текст": "Куда ставить посуду?!",
  "видеопромпт": "СТИЛЬ: UGC… ФОРМАТ: вертикальный 9:16. НЕГАТИВ: …",
  "видеопромпт_english": "UGC handheld smartphone look… 9:16 vertical…"
}
```

## License

Template and examples: MIT. The desktop application and bot are proprietary.
Screenshots: `assets/`.
