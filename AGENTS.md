# AGENTS.md — Contributor & Cloud Agent Guidelines (`antigravity-starlight-suite`)

> **中文摘要（家规）**：本文件供 Google Jules 等云端自动编程代理遵循。所有视觉审美、配色、动效与美术素材均由作者本地实机打磨定稿，**严禁云端代理擅自改动视觉样式与素材**；请专注于 CI 自动化质检、单元测试、文档/模板维护与明确的跨平台脚本 Bug 修复，所有改动一律通过 Pull Request 提交审阅。

---

## 1. Project Architecture & Hard Invariants

- **Zero third-party dependencies**: No `package.json`, no `npm install`. All Node.js scripts (`scripts/*.mjs`) must use only Node.js `>= 18` built-in standard libraries (`node:fs`, `node:http`, `node:net`, `node:crypto`, `node:path`, `node:child_process`, `node:url`).
- **100% Zero-Invasive**: Never modify official Antigravity binaries (`Antigravity.app`, `Antigravity.exe`, `app.asar`).
- **Loopback-Only Security**: Both the CDP port (`--remote-debugging-address=127.0.0.1`) and the live wallpaper media server in `scripts/launch-starlight.mjs` MUST bind strictly to `127.0.0.1` and enforce path-traversal protection (`path.basename` / extension allowlist).
- **Windows 4-Slot Static Wallpaper Editor Invariant**:
  - `assets/wallpapers/presets.json` MUST remain strictly the 4 static image presets (`a-light`, `a-dark`, `b-light`, `b-dark`) so `windows/installer/WallpaperEditor.cs` (fixed 4-column studio) never breaks.
  - Built-in animated live wallpapers belong exclusively in `assets/wallpapers/live-presets.json`.
- **Localization Positioning**: Antigravity now ships native Simplified Chinese; `packs/zh-CN/` (`--with-zh` / `-WithZh`) is an optional legacy/fallback pack (off by default).

---

## 2. Do-Not-Touch Visual & Artistic Boundaries

Unless a task explicitly specifies a targeted logic bug fix in one of these files, **DO NOT modify**:
- Any binary/media file under `assets/` (`.webp`, `.mp4`, `.wav`) or `docs/preview/`.
- Visual aesthetics, color palettes, glass opacities, animation timings, particle math, or SVG artwork in:
  - `core/star-skin.js`
  - `core/star-motion.js`
  - `core/star-composer.js`
  - `core/star-pet.js`
- `LICENSE`, `NOTICE.md` attribution terms.

---

## 3. Ideal Tasks for Cloud Agents (Jules)

- **CI & Automated Testing**: GitHub Actions workflows (`.github/workflows/ci.yml`), Node.js syntax/bundle/JSON/media-server tests, shell/PowerShell lint checks.
- **Repository Hygiene & Templates**: `.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE.md`, `CHANGELOG.md`, broken-link checks.
- **Documentation Sync**: Keeping `README.en.md`, `README.md`, and `ASSETS.md` accurate, typo-free, and aligned.
- **Targeted Non-Visual Bug Fixes**: Edge cases in `scripts/build-bundle.mjs`, `scripts/launch-starlight.mjs`, `install.sh`, `uninstall.sh`, `windows/*.ps1`, or JSON dictionary entries in `packs/zh-CN/zh-CN.json`.

---

## 4. Mandatory Verification Before Opening a PR

Run these checks and include the output in the PR description:

```bash
# 1. Syntax check all JS/MJS scripts
node --check scripts/build-bundle.mjs
node --check scripts/launch-starlight.mjs
node --check core/star-skin.js
node --check core/star-motion.js
node --check core/star-composer.js
node --check core/star-pet.js

# 2. Validate JSON files
python3 -c '
import json, glob
for p in glob.glob("assets/**/*.json", recursive=True) + glob.glob("packs/**/*.json", recursive=True):
    json.load(open(p, encoding="utf-8"))
    print("JSON OK:", p)
'

# 3. Verify both default and --with-zh bundle builds pass (do NOT commit generated dist/ artifacts)
node scripts/build-bundle.mjs --out /tmp/starlight-ci-en.js
node scripts/build-bundle.mjs --with-zh --out /tmp/starlight-ci-zh.js
rm -f /tmp/starlight-ci-en.js /tmp/starlight-ci-zh.js
```

Keep PRs focused, small, and easy to review. Write clear PR summaries (bilingual Chinese + English preferred).
