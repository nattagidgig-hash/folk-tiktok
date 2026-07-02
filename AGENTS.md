# AGENTS.md

Project: **folk-tiktok-59s** — Thai teaching toolkit for folk artists making 59s TikTok videos. Single-file web app + printable handbook.

**Before doing anything, read `HANDOFF.md` (full context + current state + gotchas) and `CLAUDE.md` (architecture + commands).**

Fast facts:
- Live site: https://folk-tiktok-artists.pages.dev — deploy with `wrangler pages deploy web --project-name folk-tiktok-artists --branch main --commit-dirty=true`
- The whole app is `web/index.html` (inline CSS/JS + data literals). No framework, no build, no tests.
- Validate before deploy: `node -e 'const fs=require("fs"),vm=require("vm");new vm.Script(fs.readFileSync("web/index.html","utf8").match(/<script>([\s\S]*?)<\/script>\s*<\/body>/)[1]);console.log("JS OK")'`
- Rebuild handbook: `pandoc "คู่มือคลิป-TikTok-59วิ-ศิลปินพื้นบ้าน.md" -o "คู่มือคลิป-TikTok-59วิ-ศิลปินพื้นบ้าน.docx" --from gfm`

Do-not-break rules (details in HANDOFF.md): keep `SCRIPTS`/`SCRIPTS_MID`/`META` aligned by the fixed 9-art order; spinner hook reel pulls from the 200-hook pool and reels stay dialect-neutral; fonts are vendored offline (no Google Fonts link); script dialogue stays dialect-authentic and human.
