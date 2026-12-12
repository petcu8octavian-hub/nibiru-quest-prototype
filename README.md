# NIBIRU Quest — HackStage prototype

Live demo: https://nibiru-quest-hackstage.medeea-teodoraa.chatgpt.site/quest

## Source and setup
Download the delivery ZIP in this repository. Extract it, then extract NIBIRU-Quest-Repository.zip. Open the nibiru-quest-prototype folder for the full source, assets, SQL schema, documentation and tests.

Requires Node.js 22+. Run `npm start` or `node scripts/local.mjs`; open http://localhost:3000/quest. Run `npm test` for 19 checks. No external packages or AI API key are needed locally.

Local sample users: Octavian, Medeea, HackStage and Admin. Local-only password: DemoQuest2026! Only Admin accesses the dashboard. Online access instructions are in START-AICI.html / CITESTE-MAI-INTAI.txt in the delivery package.

## Features
RO/EN UI, profile/planet/time preferences, deterministic recommendations and hints, QR camera scanner with jsQR fallback, photo/video evidence, manual admin review, separate progress, XP and demonstration rewards. Story/Post preparation uses device sharing and confirmation in Instagram.

Frontend: HTML/CSS/JavaScript modules. Backend: Cloudflare Worker, D1 and R2. Local progress persists in JSON; local media disappears on restart.

## Simulation
A clearly labelled fixed scenario models 1,200 participants, 20 fictional brands, 960 buyers, 2,590 purchases and RON 177,800 in brand sales. Hypothetical sponsorships of RON 480,000 and RON 17,780 commissions total RON 497,780 simulated NIBIRU gross income. Sponsorships are an ambitious, unvalidated assumption. No real transactions or partnerships.

## AI disclosure and limits
Codex assisted development, debugging, tests and documentation. Personalization uses local rules, not an external generative AI API. Media review is manual; static QR does not prove presence. Authentication is for demonstration. See the source README, docs and third-party notices for full details. Independent concept, not official NIBIRU software.

The package also contains the original PowerPoint and 30-second presentation video.
