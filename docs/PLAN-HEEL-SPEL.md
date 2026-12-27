# Death Rally — plan heel spel (26 dec 2026, opdracht Joris 23:37)

Private lanes toegestaan (Joris 23:36). Vaaya-helper lokaal werkt; balans via Vaaya.
Single-file `index.html`, canvas 2D, telefoon eerst (390×844 screenshot-poort per milestone, leeg canvas = fail).

- M1 core race: gedaan, commit 474c5d2 (circuit, 6 auto's, 3 rondes, posities, sturen schermhelften).
- M2 wapens: VUUR-knop multitouch (sturen + schieten tegelijk), projectielen, HP 100, schade 12/schot, cooldown 0,28s, rook <40 HP, explosie + uitgeschakeld bij 0 HP (respawn na 3s met 50 HP, verliest snelheid), kill = $100, AI schiet vanaf ronde 2.
- M3 AI + tracks: 3 tracks (Ovaal, Acht, Nier — parametrische vormen), trackkeuze in menu, AI inhaal/verdedig/fouten, begrensde rubber-banding (±4%), checkpoints (kwartpunten in volgorde) voor lap-telling.
- M4 shop/Adversary: prijzengeld 500/350/250/180/120/80, upgrades snelheid/pantser/wapen/grip 3 levels (Vaaya-balans, prijzen geschaald), localStorage save + reset, Adversary "VEX" zwart/rood escaleert per race (HP/schade/agressie), zoekt speler op.
- M5 polish/QA: menu, pauze, geluid WebAudio (motor/schot/treffer/finish, mute, pas na eerste touch), trilfeedback, deeltjes, schermschudden licht, DPR-canvas, QA via autotest-params + screenshots, live Pages verifiëren.

Acceptatie per milestone: screenshot telefoonformaat niet-leeg + geen console-errors (autotest-state), commit/push.
Eerlijk: echte iPhone-test (multitouch/geluid) blijft Joris; headless dekt logica/render.

- M6 origineel-richting (27 dec 2026): vrije top-down physics (draaiend sturen, GAS/REM apart, drift via laterale grip, muur-/auto-botsingen met vonken en schade), scrollende camera + minimap, donkere gritty gfx, bandensporen, rook, olie/minen/explosieve vaten, wapen voorop, metalen HUD met ARMOR-balk. Tuning mede via Vaaya-lane.
