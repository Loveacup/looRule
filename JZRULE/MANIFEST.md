# JZRULE Manifest

| File | Rules | Default Surge Policy | Purpose |
| --- | ---: | --- | --- |
| `surge/00-core/direct.list` | 11 | `DIRECT / 🎯 全球直连` | Stable direct overrides, domestic DoH domains, and `bytedapm.com` TikTok counter-rule |
| `surge/00-core/intercept.list` | 1 | `🛑 广告拦截` | Migrated legacy `CustomIntercept.list` |
| `surge/00-core/custom-direct.list` | 8 | `🎯 全球直连` | Migrated legacy `CustomDirect.list` |
| `surge/00-core/proxy.list` | 2 | `🐟 漏网之鱼` | Legacy proxy-only exceptions split from `custom-gfw` |
| `surge/10-ai/ai-selected.list` | 41 | `✴️ Ai` | Curated AI services and developer tools (1A: excludes `orca.dev` / `onorca.dev`, which stay inline targeting Asia auto) |
| `surge/10-ai/anthropic.list` | 18 | `✴️ Anthropic` | Anthropic / Claude strict domains, IPs and official exact telemetry host (no generic Datadog/third-party roots; no `storage.googleapis.com`) |
| `surge/10-ai/chatgpt-voice.list` | 859 | `🎙️ ChatGPT Live` | OpenAI ChatGPT Voice prefixes (859 IPv4 CIDRs, no-resolve) |
| `surge/10-ai/gemini.list` | 32 | `❇️ Gemini` | Gemini, AI Studio, NotebookLM, Antigravity, CloudCode, Firebase Studio, IDX (no ads/telemetry domains; `goog`/`pkg.dev` moved to google-unified) |
| `surge/10-ai/openai.list` | 29 | `🅾️ OpenAI` | OpenAI strict exclusive domains/endpoints including WorkOS/Sentry/openai-api.arkoselabs/chatgpt.livekit.cloud (multitenant shared roots removed) |
| `surge/20-dev/devtools.list` | 11 | `🐙 GitHub / DevTools` | Development helper domains, package registries, and GitHub legacy/owned gap closers |
| `surge/20-tools/productivity.list` | 33 | `🧰 生产力工具` | Generic productivity, creative and collaboration SaaS (includes typeless) |
| `surge/30-region/hk.list` | 7 | `🇭🇰 香港优选` | Hong Kong regional exceptions (MakerWorld removed) |
| `surge/30-region/jp.list` | 12 | `🇯🇵 日本优选` | Japan regional exceptions |
| `surge/30-region/sg.list` | 7 | `🇸🇬 新加坡优选` | Singapore regional exceptions |
| `surge/30-region/tw.list` | 0 | `🇼🇸 台湾优选` | Empty placeholder; not referenced by the active profile |
| `surge/30-region/us.list` | 6 | `🌎 自动 · 北美` | North-America regional exceptions |
| `surge/40-app/3d-printing.list` | 23 | `🖨️ 3d打印` | 3D printing sites and services |
| `surge/40-app/discord.list` | 29 | `💬 Discord` | Discord domains extracted from cached legacy-upstream resource |
| `surge/40-app/google-unified.list` | 23 | `📢 Google` | 20 Google ads/telemetry domains + `dl.google.com` + `goog` + `pkg.dev`; unified Google route synced with Gemini |
| `surge/40-app/helldivers2.list` | 12 | `🎮 Steam` | Helldivers 2, Steam/Valve, and CDN gap closers |
| `surge/40-app/makerworld-direct.list` | 2 | `DIRECT` | MakerWorld China domestic endpoints |
| `surge/40-app/makerworld-global.list` | 2 | `🧰 生产力工具` | MakerWorld international endpoints |
| `surge/40-app/media-extra.list` | 21 | `🌍 国外媒体` | News, media and production-related extra domains (Ground News, Substack, linux.do, Huangguo domains) |
| `surge/40-app/paypal.list` | 6 | `💳 PayPal` | PayPal production inline rules |
| `surge/40-app/saily.list` | 3 | `📱 Saily` | Saily production inline rules |
| `surge/40-app/steam-download.list` | 24 | `🎮 Steam · 游戏下载` | Steam CDN download domains |
| `surge/45-security/anti-leak.list` | 20 | `REJECT` | Precise WebRTC/STUN leak-blocking hostnames |
| `surge/45-security/cloudflare-challenge.list` | 5 | `🛡️ CF 验证` | Targeted Cloudflare challenge / Turnstile sites |
| `surge/45-security/foreign-doh.list` | 14 | `🛡️ DoH 专用出口` | Foreign DoH service endpoints |
| `surge/45-security/leak-test.list` | 11 | `🐟 漏网之鱼` | DNS/WebRTC leak-test sites routed with foreign DoH |

Last updated: 2026-12-26.

Notes:
- Stage 1 v2 4A cleanup removed nine large v1 copies: `adobe`, `apple-extra`, `bing-extra`, `china-media`, `global-media-extra`, `google-extra`, `private-tracker`, `sony-origin`, `youtube-extra`. Those gaps now come from active maintained upstreams or the five explicitly archived legacy-upstream lists referenced only from the main profile.
- Archived legacy-upstream `blackmatrix7` lists (Google, Adobe, Sony, PrivateTracker, ChinaMedia) are not mirrored here; the main profile marks them `# [归档暂留观察]`.
- Active pinned ACL4SSR lists are limited to `SteamCN.list` (2026-11-28) and `GoogleFCM.list` (2026-11-21).
- Strict AI lists exclude shared multi-tenant infrastructure roots; `DOMAIN-SUFFIX,goog` and `DOMAIN-SUFFIX,pkg.dev` are routed in `40-app/google-unified.list` (23 rules).
- `10-ai/core.list` was removed (unreferenced duplicate).
- `30-region/tw.list` is empty after moving `bybit.com` to `🪙 Crypto`; active profile omits the reference.
- Root `Custom*.list` files remain untouched legacy compatibility sources.
