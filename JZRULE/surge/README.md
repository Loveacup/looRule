# Surge Rule Overlay

These files are designed for Surge `RULE-SET` / `DOMAIN-SET` references.

Each file contains only match rules, not policy names. The active Surge profile
decides the target policy:

```text
RULE-SET,https://raw.githubusercontent.com/Loveacup/looRule/main/JZRULE/surge/20-tools/productivity.list,🧰 生产力工具,update-interval=86400
```

Do not put local-only process paths, private LAN routes, or DoH egress IP locks
here. Those stay in the main Surge profile.

## Active Layout (2026-12-26 Stage 1 v2)

- `00-core/`: direct exceptions (incl. domestic DoH + `bytedapm.com`), custom direct, intercept, proxy
- `10-ai/`: strict Anthropic / OpenAI / Gemini / ChatGPT Voice / curated AI lists (shared multi-tenant roots removed; `goog`/`pkg.dev` routed via Google); `ai-selected` excludes `orca.dev`/`onorca.dev` (kept inline targeting `🌏 自动 · 亚洲`)
- `20-dev/`, `20-tools/`: developer helpers and productivity SaaS
- `30-region/`: regional exceptions (`tw.list` empty; not referenced)
- `40-app/`: lightweight app/game/media lists; `google-unified.list` holds the 20 Google ads/telemetry domains plus `dl.google.com`, `goog`, and `pkg.dev` (23 rules)
- `45-security/`: anti-leak, leak-test, foreign DoH, Cloudflare challenge lists

The nine large v1 copies (`adobe`, `apple-extra`, `bing-extra`, `china-media`,
`global-media-extra`, `google-extra`, `private-tracker`, `sony-origin`,
`youtube-extra`) were removed in 4A. Their coverage now comes from maintained
upstreams, the five archived legacy lists marked in the main profile, or the
small `google-unified.list` above.

## Legacy Custom Migration

Root-level `Custom*.list` files are retained untouched for history and compatibility. Active Surge references should use these JZRULE files instead:

- `00-core/custom-direct.list` -> `🎯 全球直连`
- `00-core/intercept.list` -> `🛑 广告拦截`
- `30-region/hk.list` -> `🇭🇰 香港优选`
- `30-region/sg.list` -> `🇸🇬 新加坡优选`
- `30-region/jp.list` -> `🇯🇵 日本优选`
- `30-region/us.list` -> `🌎 自动 · 北美`
- `00-core/proxy.list` -> `🐟 漏网之鱼`
- `45-security/cloudflare-challenge.list` -> `🛡️ CF 验证`

`90-temp/custom-gfw.list` is no longer active; remaining proxy-only exceptions live in `00-core/proxy.list`.
`10-ai/core.list` was removed as unreferenced.

## Security / Challenge Rules

`45-security/cloudflare-challenge.list` is intentionally targeted. Broad
Cloudflare infrastructure falls back to the maintained Repcz Cloudflare list.
`45-security/anti-leak.list` blocks precise public STUN hosts only; it must not
use broad keyword matching. `45-security/leak-test.list` pairs with foreign DoH
locks in `[Host]`.
