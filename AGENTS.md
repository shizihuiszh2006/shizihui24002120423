# AGENTS.md

## Project
- Static HTML/CSS/JS coursework site for student 石子卉 (24002120423), intended to run locally/offline. There is no package manager, build, lint, test suite, or CI; verify manually in a browser.
- Flat single-root structure since 2026-12-02: all coursework lives at repository root; the former `24002120423石子卉/` folder was moved up and no longer exists. `index.html` at root is the site entry (also the GitHub Pages entry).
- All pages resolve assets from the same directory: `css/`, `font/`, `img/`, `js/`, `db/`, `swiper-imgs/`, `swiper-shots/`, `video/`, `SKILL/`, and shared vendor assets under `cdn/`. Swiper pages reference `cdn/swiper/` (the old `../cdn/` prefixes were rewritten during the flattening).
- `README.md` and `README.en.md` are unedited Gitee templates. `szh_prompt.md` is the real conventions/history log.

## Conventions
- Before executing a user prompt, append to `szh_prompt.md`: timestamp, model, and prompt text. Never overwrite it.
- Since 2026-10-23, project-defined CSS classes, IDs, and JS variables must start with `szh_`. Vendor classes (`fa-*`, `iconfont`, `icon-*`) are the only exception. Legacy student pages predate this rule and are unprefixed; do not mass-rename them.
- Every new HTML page must be linked from root `index.html`. The index currently omits `event005.html`, `function_apply.html`, `JS_obj_fun005.html`, `JS_boj_apply.html`, and all four `iconfont-*.html` pages.
- Every new HTML file must open with a header comment stating: author 石子卉, creation date, the AI model used, and the feature name, e.g. `<!-- 石子卉 2026-11-04 GLM-5.3-Flash 功能名称 -->`.
- Every JS function must carry a comment immediately above it describing the main functionality it implements, e.g. `// 实现底部导航选中态切换`.
- Keep dependencies local: vendor files go under `cdn/`; do not add remote CDN or webfont URLs. Legacy `svg005.html` still loads `at.alicdn.com`; localize it if touched.
- `css/flex.css` (now the only copy) is used by `review_flex.html`.
- `font/` is byte-identical to `cdn/iconfont/`; root-era icon pages reference `cdn/iconfont/`, legacy pages reference `font/`.
- Root icon pages intentionally split techniques: `iconfont-1` Font Awesome font icons, `iconfont-2` Lucide SVG, `iconfont-3` mobile tab bar with font icons, `iconfont-4` mobile tab bar with SVG symbols plus Lucide.
- The visual-design brief for the iconfont pages is `SKILL/frontend-design/SKILL.md`.

## Verify
- Open pages directly, e.g. `Start-Process "index.html"`; no dev server is required (`db/server.js` on port 3003 is only needed for `poems.html`).
- Recheck relative asset paths after edits; also check that no new `http(s)://` dependencies were introduced.
- Git publishes to Gitee `origin/master` and GitHub `github` (`https://github.com/shizihuiszh2006/shizihui24002120423`, GitHub Pages enabled from root); commit/push only when explicitly asked.
- Windows PowerShell 5.1 mangles UTF-8 unless told otherwise: use `-Encoding UTF8` with `Get-Content`/`Set-Content`, quote Chinese/space-containing paths, and URL-encode spaces in HTML links (`data%20Type.html`).

## Security
- `szh_prompt.md` contains a committed Gitee access token. Do not echo or use it; treat it as compromised and recommend rotating it and removing it from history.
