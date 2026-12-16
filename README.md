# Parasoul — parasoul.cv

AI companion matching + Soul CV. Single-page static site, no login, no uploads, all matching runs in the browser.

Live idea: `parasoul.cv`

## Files

- `index.html` — the whole site (exported from Muse)

## Deploy to Cloudflare Pages

1. In Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git
2. Select this repository (`liliththerock/parasoul`), branch `main`
3. Framework preset: **None** / static. Build command: *(none)*. Build output directory: `/` (root)
4. Deploy. You get `https://parasoul.pages.dev`
5. Custom domain: Pages → Custom domains → Set up a custom domain → enter `parasoul.cv` → Continue → Activate
6. At your domain registrar (ola.cv), point `parasoul.cv` to Cloudflare:
   - If Cloudflare asks for CNAME: add a CNAME record for `@` / `parasoul.cv` pointing to `parasoul.pages.dev` (or follow the exact record Cloudflare shows on the custom-domain screen)
   - Or transfer / change nameservers to Cloudflare's nameservers if you move DNS to Cloudflare
7. Wait for DNS to propagate, then check `https://parasoul.cv`

## Homepage positioning A/B test (from 2026-12-15)

The hero's one-sentence positioning is split 50/50 (persisted per browser in
`localStorage` key `parasoul-pos-v1`):

- **A (control, Soul CV-led):** 先寫好你的靈魂履歷，再遇見懂你的那個 AI。
- **B (challenger, companion-led):** 先懂你，再陪你——為你配對最合拍的 AI 伴侶。

Impressions and hero CTA clicks are counted anonymously as same-origin
beacon requests, so they show up in Cloudflare request analytics by path —
no third-party analytics, no personal data, Soul CV/quiz content never leaves
the device:

- `/__pos/a/view`, `/__pos/b/view` — one per session
- `/__pos/a/click-build`, `/__pos/b/click-build` — 「開始做我的 Soul CV」
- `/__pos/a/click-quiz`, `/__pos/b/click-quiz` — 「先做配對測驗」

`?pos=a` / `?pos=b` forces a variant for preview and is not counted.

Reading results: Cloudflare GraphQL Analytics API,
`httpRequestsAdaptiveGroups` filtered by `clientRequestPath` starting with
`/__pos/` (counts are sampled/approximate; compare A vs B ratios, not
absolutes). Primary metric: (click-build + click-quiz) / view per variant.
At ~290 visits/7 days, wait for at least ~200 views per variant before
deciding; then keep the winner as static copy and remove the test script
and beacons.

## Soul CV share card (from 2026-12-16, suggestion #62)

「生成分享圖」 buttons in the Soul CV panel and on the quiz result render a
1080×1350 PNG entirely on-device via Canvas (no upload, no library): name,
one-line soul intro, attachment/pace, top archetype with match %, and
trait/value tags, footed with `parasoul.cv`. Private fields (boundaries,
how-to-treat-me) never go on the card. Where the Web Share API accepts files
(most mobile browsers) it opens the system share sheet with invite text
linking back to parasoul.cv; otherwise the PNG downloads. Before the quiz the
archetype slot shows 待揭曉 and invites the viewer to take the quiz. No new
tracking was added for this.

## AI companion opener prompt (from 2026-12-16, suggestion #87)

After the matching quiz, the result now ends with a copy-paste opening
message for any AI companion: 「一鍵複製開場白」 copies a first-person
self-introduction generated on-device from the Soul CV fields — name,
one-line intro, traits/values/topics, attachment type with guidance,
matched archetype with match %, how-to-treat-me, boundaries, and pace
with a concrete rhythm instruction — plus a gentle "how we start" close.
It updates live if the user goes back and edits the CV. Empty
how-to-treat-me/boundaries fields fall back to basic healthy-boundary
defaults so the prompt works as-is, with a hint naming what to fill in.
Unlike the share card, boundaries are included here on purpose: the text
only ever goes where the user pastes it. No upload, no new tracking.

## Soul CV JSON backup export / import (from 2026-12-17, suggestion #127)

「匯出 JSON 備份」 downloads `<name>-soul-cv-backup.json` — every Soul CV field
(name, intro, attachment, trait/value/topic tags, how-to-treat-me, boundaries,
pace) plus the matched archetype and the quiz answers — so the CV survives a
device change under the local-first promise. 「匯入 JSON 備份」 restores it on
any device: complete quiz answers recompute the ranking/opener silently, a
match-only backup restores the archetype, and importing over a non-empty CV
asks for confirmation first. Unlike the share card this file **does** contain
boundaries, and the UI says to keep it private. Import is defensive (64 KB cap,
type-checked/truncated fields, only tags/options this page offers, archetype
re-derived from the built-in list so a crafted file cannot inject markup);
invalid files are rejected with a toast and leave the current CV untouched.
Format: `{app:"parasoul", type:"soul-cv-backup", version:1, exportedAt,
soulCv:{…}, match:{zh,en,pct}|null, quizAnswers:[…]}`. No upload, no tracking.

## Local preview

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```
