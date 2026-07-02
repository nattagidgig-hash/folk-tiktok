# Handoff — folk-tiktok-59s

## Session End: 2026-07-02 12:22 GMT+7

### Current State
- **9 tabs**: หน้าแรก, เปิดคลิป, บท, มุมกล้อง, แคปชั่น, 🎬 ตัดต่อ, 📋 เครื่องมือ, 💡 ไอเดีย, 🎨 ปกคลิป
- **1332 lines** in `web/index.html` (single file)
- **10 PNG cover images** in `web/`
- Deployed live at `folk-tiktok-artists.pages.dev`

### What Was Built
1. Footer changed to "สร้างโดย Gig Nattagid (087-443-4457)"
2. Hero + 9 section cover images (hooks, guide, scripts, shots, spin, edit, edit-pro, edit-capcut, angles)
3. 🎬 ตัดต่อ tab — 7-section CapCut editing guide + CapCut external link
4. 📋 เครื่องมือ tab — FAQs, hashtags per art, comment templates, 30-day content plan, printable checklist
5. 💡 ไอเดีย tab — 3 formula cards, 3 example prompts (with copy buttons), storyboard, 2 AI megaprompts
6. 🎨 ปกคลิป tab — 4 ChatGPT Image 2 prompt templates with copy
7. Desktop layout (@media min-width 900px)
8. Mobile overflow fix (3-layer iOS Safari defense)
9. Angles lightbox (click-to-zoom)
10. Various bug fixes: stray `</section>`, missing `</div>`, CSS outside `<style>`

### Known Issues / Gotchas
- File is 1332 lines and growing — consider splitting into multi-file if further expansion needed
- No git repo (no safety net for rollback)
- CSS leak bug (fixed): ensure media queries stay inside `<style>`
- iOS overflow took 3 attempts to fully fix

### Deploy Command
```bash
wrangler pages deploy web --project-name folk-tiktok-artists --branch main --commit-dirty=true
```

### Validate Before Deploy
```bash
node -e 'const fs=require("fs"),vm=require("vm");new vm.Script(fs.readFileSync("web/index.html","utf8").match(/<script>([\s\S]*?)<\/script>\s*<\/body>/)[1]);console.log("JS OK")'
```
