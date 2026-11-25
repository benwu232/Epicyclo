# Epicyclo Homepage & Docs

Public-facing product website and bilingual documentation for Epicyclo, defining the canonical user-facing terminology used across English and Chinese pages.

## Language

**Minimum macOS Requirement**:
The lowest macOS release supported by Epicyclo, expressed as `macOS 14+` in compact badges and metadata, and `macOS 14 (Sonoma) and above` / `macOS 14.0 (Sonoma) or later` (Chinese: `macOS 14 (Sonoma) 及以上版本` / `macOS 14.0 (Sonoma) 及以上版本`) in full descriptions, without enumerating newer macOS releases.
_Avoid_: macOS 13, macOS 13+, Ventura, enumerating later versions such as Sequoia or Tahoe

**External Trackpad**:
Apple's standalone multitouch trackpad supported alongside built-in MacBook trackpads, written as `Apple Magic Trackpad` in English (and compact Chinese badges) and `Apple 妙控板 (Magic Trackpad)` in Chinese prose.
_Avoid_: Mac Trackpad, Mac 妙控板

**Universal Binary**:
A single macOS application package supporting both Apple Silicon and 64-bit Intel Macs natively.
_Avoid_: Apple Silicon only

**国内下载源 (Domestic Download Source)**:
The Gitee mirror (`benwu232/Epicyclo`) serving DMG downloads on Chinese pages (`index_zh.html`, `README_zh.md`), always linked version-agnostically through its `releases/latest` page; the latest version number is shown only after being confirmed live and hidden when it cannot be confirmed. GitHub Releases remains the explicit fallback (备用通道).
_Avoid_: pinned version deep links (e.g. `v1.0.11`), unconfirmed version numbers, `YOUR_GITEE_USER` placeholders

**B 站视频源 (Bilibili Video Source)**:
Bilibili as the primary demo-video channel on Chinese pages, embedded with danmaku (bullet comments) disabled and linked by BV id, using locally stored thumbnails; YouTube remains the explicit fallback (备用通道).
_Avoid_: TODO BVID placeholders, hotlinked Bilibili cover images (Referer-protected)
