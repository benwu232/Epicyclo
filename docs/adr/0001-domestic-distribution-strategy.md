# Domestic Distribution Strategy for Chinese Pages

Status: accepted

## Context

Users in mainland China cannot reliably download DMG installers from GitHub Releases or play embedded YouTube demo videos. At the same time, Epicyclo uses Sparkle (`appcast.xml`) for in-app updates, and `index_zh.html` dynamically syncs the latest release on load from both Gitee API v5 and the GitHub API.

Verified facts underpinning this amendment: the Gitee API v5 endpoint `GET /api/v5/repos/benwu232/Epicyclo/releases/latest` returns 200 JSON with `Access-Control-Allow-Origin: *` for anonymous browser requests, and Gitee's direct `releases/download/...` asset URLs serve anonymous browser downloads without any CAPTCHA (verified 200 `application/octet-stream`, ~8.5 MB DMG, final hop on `foruda.gitee.com`); the CAPTCHA dialog appears only on the Gitee release page itself, not on direct asset links.

## Decision

1. **Decouple Chinese pages to domestic mirrors with explicit fallbacks**: `index_zh.html` and `README_zh.md` default to Gitee Releases for DMG downloads and Bilibili (`player.bilibili.com` with `danmaku=0`) for demo videos, while retaining GitHub Releases and YouTube as secondary fallback links for users who prefer them. Primary download buttons are statically linked to the version-agnostic `releases/latest` pages (`https://gitee.com/benwu232/Epicyclo/releases/latest` and `https://github.com/benwu232/Epicyclo/releases/latest`), never to pinned version URLs, so the static markup cannot go stale.
2. **Auto-detect the latest release via dual-source sync; hide the version on failure**: `initReleaseDownload()` queries the Gitee API v5 and the GitHub API concurrently. On success it upgrades the primary domestic buttons (`.domestic-download-link`) to the Gitee direct DMG asset URL (re-adding the `download` attribute), points `.github-fallback-download` at the GitHub direct DMG asset, and reveals the version texts (`heroVersionTag`, `versionMeta`/`versionNumber`) only after a confirmed `tag_name`. If both APIs fail (and no cached result exists), the version number stays hidden and the buttons keep their static `releases/latest` page links — a stale version is never displayed. Results are cached in `localStorage` for 30 minutes; the cached direct links are stable per tag. This supersedes the earlier GitHub-only sync that never touched the primary domestic buttons.
3. **Host video thumbnails locally**: Because Bilibili image URLs enforce Referer hotlink protection, demo thumbnails for the Chinese page are stored locally under `assets/` instead of fetching from `img.youtube.com` or Bilibili.
4. **Keep `appcast.xml` on GitHub Releases**: Sparkle's in-app updater requires unauthenticated direct DMG downloads, whereas Gitee Releases frequently redirects anonymous requests to a login page, and public GitHub proxies (e.g., `ghproxy`) introduce availability and integrity risks.

## Considered Options

- **Cloudflare R2 + custom domain**: Supports unauthenticated direct links for both web downloads and `appcast.xml` with generous free egress, but requires domain/DNS setup and potential billing configuration. Deferred for now.
- **Public GitHub proxy prefixes in `appcast.xml`**: Rejected due to unpredictable uptime and potential interference with Sparkle update verification.
- **Pinned version deep links in static markup**: The original state — primary buttons hardcoding versioned DMG URLs (e.g. `v1.0.11`) that went stale on every release; replaced by version-agnostic `releases/latest` static links plus the runtime direct-link upgrade.

## Consequences

- Release maintainers must mirror new DMG builds to Gitee Releases and verify unauthenticated download behavior; the static page links (`releases/latest`) and the version display need no manual syncing.
- If Gitee ever changes its anonymous-download or API behavior (e.g. a CAPTCHA on asset URLs), the runtime sync degrades gracefully to the `releases/latest` pages with the version number hidden; re-verify direct-asset behavior before relying on it again.
- In-app Sparkle updates (`appcast.xml`) continue to rely on GitHub Releases access until a dedicated direct-link object store (such as Cloudflare R2) is adopted.
