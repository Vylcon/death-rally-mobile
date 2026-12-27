# Death Rally swarm-run 2026-12-27 (Vaaya-lane, Muse codeert niet)

Branch: `swarm/vaaya-m1-m5-20261227` (main/live ongemoeid: main stond al op remake b5ffa8a voorbij M5).
Lane: Vaaya `vaaya/free` via `~/workspace/custom-connectors/custom.vaaya/bin/vaaya.py`.
Muse: alleen prompts/orchestratie, mechanisch toepassen (cp naar index.html), screenshot-test 390x844 headless + versnelde testharness op testkopie. Geen eigen gamecode.
Push: GEBLOKKEERD — SSH `Permission denied (publickey)`, GitHub-connector `not_connected`. Commits staan lokaal op de branch.

| Milestone | Lane | Pogingen | Resultaat | Screenshot | Commit |
|---|---|---|---|---|---|
| M1 probe A gritty vs B arcade | Vaaya | A 3x (afkapping, syntaxfout, speelbaar), B 3x (knoppen/minimap, zwart, rood/knoppen) | A gekozen als basis | screenshots/swarm/m1-a.png, m1-a-race.png, m1-b.png, m1-b-race.png | 0d19800 |
| M2 wapens | Vaaya | 3x (afkapping+zwart, GAS afgesneden, geaccepteerd) | VUUR/HP/explosie/respawn/$100 | screenshots/swarm/m2.png, m2-race.png | 8b83671 |
| M3 tracks/AI | Vaaya | 3x (afkapping, geaccepteerd te donker, afkapping) | menu OVAAL/NIER/ACHT, rubber-banding; basis = poging 2 | screenshots/swarm/m3.png, m3-start.png, m3-race.png | 5fc6d90 |
| M4 shop/VEX | Vaaya | 3x (afkapping, shop ok te donker, helder gefixt) | shop 4 upgrades/save/reset, prijzengeld, VEX | screenshots/swarm/m4.png, m4-start.png, m4-race.png, m4-shop.png | 560b037 |
| M5 polish | Vaaya | 1x HTTP 429 | GEBLOKKEERD (429 = harde stop, geen retry); prompt klaar in swarm/m5-prompt.txt | — | — |

Ruwe lane-output per poging: `swarm/m*-raw.json`, prompts: `swarm/m*-prompt.txt`, lane-versies: `swarm/m1-a.html`, `m1-b.html`, `m2.html`, `m3.html`, `m4.html`. index.html = M4-versie.
Bekende gebreken M4: minimap ontbreekt/zwak, AI-doorstroom en finish-flow niet end-to-end bewezen in harness (auto rijdt rechtdoor zonder sturing), echte iPhone-test (multitouch/geluid) niet gedaan.
Vervolg: zodra Vaaya weer antwoordt, M5-prompt opnieuw sturen (max 3 pogingen), screenshot-testen, committen; daarna branch pushen zodra GitHub-toegang werkt en pas mergen na Joris' oordeel vs remake op main.
