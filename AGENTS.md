# Instructions for AI assistants (Grok, Claude, etc.)

Owner: Levi Rugg — TV producer / studio head (MotorTrend, Warner Bros. Discovery). Sites are his personal brand; keep copy accurate and in his voice. Do not invent credits, numbers, or clients.

## Structure
- `tech/index.html` — whole site in one file (CSS + JS inline). Selected-work reel is the `V` array in the script; brand logos are in the `brands` section. Images live in `tech/assets/` and are referenced by relative path (`assets/...`).
- `resume/index.html` — corporate site, same single-file approach, assets in `resume/assets/`.
- `tech/tnbbc/index.html` — hidden TNBBC merch page. Products are the `PRODUCTS` array near the bottom; store link is `SHOP_URL`.

## Rules
1. Make small, targeted edits. Never rewrite a whole `index.html` — you will break layout or data.
2. Keep all asset paths relative. No external image hosts. Fonts come from Google Fonts only.
3. Keep `tech/tnbbc/` hidden: `<meta name="robots" content="noindex,nofollow,noarchive">`, `Disallow: /tnbbc/` in `tech/robots.txt`, not in `sitemap.xml`, not linked from any page.
4. Facts that must stay correct: "I built and led a production team for every show"; "Roadkill, Roadworthy Rescues and MotorTrend became franchises with annual events"; OG line "30+ Original Series | 1B+ Shorts".
5. Update `llms.txt` and `sitemap.xml` when adding/removing public content.
6. Test at phone width (≈390px) and desktop. No horizontal scroll.

## Deploy
Each folder is a Cloudflare Workers static-assets site (`tech` → red-pine-3345, `resume` → levirugg-resume). Push to `main`; deploys are configured in Cloudflare.
