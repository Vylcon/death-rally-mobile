# Death Rally Mobile — bouwplan

Status: 26 december 2026. Opdracht Joris: "Gth on hold. Alles op ander spel."
Dit spel is nu de focus van de Hive. **Niet door Muse publiceren** (Joris, 26 dec 13:01):
de Hive bouwt zelf zodra de lanes terug zijn. Muse = orchestratie/review, geen publish.

Repo: private `Vylcon/death-rally-mobile` · lokaal `~/workspace/death-rally-mobile`
README: "Top-down combat racing, mobiel, origineel beter."
Commits: `b248c0f` init, `22f6a42` "core game via Vaaya".

## Eerlijke stand van de code (gelezen 26 dec 2026, niet uitgevoerd)

`index.html`: 209 regels / 6.541 bytes, single-file canvas game — **maar afgekapt**.
Het bestand eindigt midden in `handleTouchStart()` (regel 205–209). Er is geen
sluitende `</script></body></html>`, geen game-loop, geen render/draw-functie,
geen `updateHUD()` (wel aangeroepen op regel 200), geen registratie van
touch/mouse/keyboard-listeners. Live resultaat: leeg canvas + HUD-balk, spel draait niet.

Wat er wél in code staat:

| Onderdeel | Stand |
|---|---|
| HUD/CSS | Werkt als markup: laps (`🏁 Lap 1/3`), geld (`💰 $500`), snelheid (`⚡ 0`), upgrade-knop ($200). Mobiel-vriendelijke viewport (`user-scalable=no`), `touch-action:none`, canvas 600×600 dat meeschaalt met schermbreedte. |
| Track-model | Alleen constanten: cirkelbaan, `TRACK_W=280`, `TRACK_RADIUS=160`, centrum 300,300. Geen tekening, geen botsing/randlogica. |
| Auto's | Datastructuren: speler + 3 AI, positie als hoek + `lanePos` (-1..1), kleur, lap, snelheid. AI krijgt willekeurige `aiTargetLane` en startsnelheid 0,45–0,65. Geen AI-gedrag/update. |
| Besturing | Stub: `steerX`, `steerSensitivity=1.6`, `touchActive/touchId` gedeclareerd; `handleTouchStart` breekt af vóór er iets gebeurt. Geen gas/rem, geen toetsenbord. |
| Wapens/schade | Afwezig/stub: `hasWeapon`, `cooldown`, lege `bullets[]`. Commentaar zegt expliciet: "wapens zijn puur visueel", geen health, geen schietknop. |
| Laps/finish | Alleen state: `playerLaps`, `MAX_LAPS=3`, `gameFinished`, `lastAngle` per auto. Geen rondetelling, positie, finish of herstart. |
| Economie | Half: startgeld $500, upgrade-knop werkt in code (max 3 levels, kost 200/400/600, knop wordt "✅ MAX") — maar het effect (`speedUpgrade`) wordt nergens toegepast omdat er geen update-loop is, en `updateHUD()` ontbreekt, dus in de praktijk crasht zelfs de klik-handler. Geen prijzengeld/verdienmodel. |
| Mobiel/touch | Alleen voorbereiding in CSS/meta. Geen werkende touch-besturing, geen vuurknop, geen portrait/landscape-keuze, geen DPR-scaling (canvas vast 600×600, kan wazig zijn op retina), geen geluid, geen save. |

Conclusie: dit is een skelet (HUD + datamodel + upgrade-knop), geen speelbaar spel.
Milestone 1 is dus geen "afmaken van details" maar de core loop echt bouwen,
met hergebruik van HUD, constanten en datamodel waar zinvol.

## Spec-referentie (niet publiceren, niet overnemen als code)

`~/workspace/proactivity/death-rally-fix/index.html` (148 regels) is alleen een
**spec-referentie** voor wat milestone 1–2 moeten opleveren, geen te publiceren
versie en geen code om blind te kopiëren. De spec daaruit:

- Circuit (gesloten baan), **6 auto's** (speler + 5 tegenstanders), **3 ronden**.
- HUD: lap, **positie (Pos x/6)**, geld, **🔥 VUUR-knop**, upgrade-knop.
- Sturen: **linker/rechter schermhelft** (touch), pijltjes op desktop; gas gaat vanzelf.
- Schieten op tegenstanders levert geld op; upgrades kopen tussen races;
  prijzengeld per eindpositie; finishscherm met positie + saldo + opnieuw racen.

De live/repo-versie blijft de afgekaptte code met leeg canvas tot de Hive
milestone 1 zelf bouwt en oplevert.

## Architectuurkeuze: single-file eerst, modules pas bij pijn

**Keuze: single-file `index.html` (vanilla JS + canvas 2D, geen build-stap)
t/m milestone 4.** Redenen:

1. Telefoon-testen is dan één bestand openen/hosten; geen bundler, geen
   `npm`-keten die op de E2 of in een lane kan breken.
2. Hive-lanes leveren patch-instructies/diffs als tekst zonder repo-toegang;
   één bestand met duidelijke secties (state / input / update / render / HUD)
   is het makkelijkst mechanisch te patchen en te reviewen.
3. Het spel is klein (top-down 2D, < ~2.000 regels verwacht); modules leveren
   nu alleen import-/pad-fouten op bij file:// en simpele hosting.

Afspraken binnen het bestand: vaste sectievolgorde, pure update-functies waar
mogelijk (testbaar zonder DOM), geen globale spaghetti buiten één `state`-object
zodra milestone 1 dat raakt. **Opsplitsen in modules** (`js/state.js`,
`js/track.js`, `js/ai.js`, `js/render.js`) pas als het bestand > ~1.500 regels
wordt óf twee lanes elkaar in hetzelfde bestand in de weg zitten — dan als
eigen, aparte refactor-taak met gedrag-ongewijzigd als acceptatiecriterium,
niet stiekem meegenomen in een feature.

## Lane-regels (privacy + beschikbaarheid)

- **Private code** (echte repo-code, diffs met codecontext): alleen **Pally**
  (training-opt-out aan) of **Muse** (review/architectuur, kleine mechanische fix).
  Nooit naar training-possible lanes.
- **Open concept/QA** (spelregels, balansideeën, testgevallen, tekst — zonder
  repo-code): **Kilo** (Nemotron/Auto) en **OpenRouter** free.
- Stand 26 dec: **Pally-auth is dood** (OAuth `invalid_grant`, Joris moet opnieuw
  koppelen) en meerdere lanes zitten op **daglimiet tot middernacht**. Tot die
  tijd: alleen open concept/QA-taken in de queue, private bouwtaken wachten —
  geen private code naar Kilo/OpenRouter om de stilstand te omzeilen.
- Elke bouwdiff: echte codecontext meegeven, mechanisch toepasbaar terug,
  screenshot/test als poort vóór "klaar" melden. Taken tellen ≠ oplevering.

## Milestones

### M1 — Speelbare core race op telefoon
Bouw de ontbrekende core in `index.html`: game-loop (`requestAnimationFrame`
met delta-time), circuit tekenen, 6 auto's (speler + 5 AI) op de baan,
automatisch gas, sturen via linker/rechter schermhelft + pijltjes,
3 ronden met lap-telling, live positie (Pos x/6), finishscherm + opnieuw racen.
HUD uit de bestaande markup hergebruiken (laps/geld/snelheid) + positie erbij.
Lane: private code → Pally zodra herkoppeld, anders Muse mechanisch;
concept/QA (startgrid, baanvorm, testlijst) → Kilo/OpenRouter.
Acceptatie:
- [ ] Op Joris' iPhone (Safari, portrait én landscape): race start, auto rijdt,
      sturen met beide schermhelften voelt direct, geen scroll/zoom van de pagina.
- [ ] 3 ronden uit te rijden; lap- en positieteller kloppen de hele race;
      finish toont eindpositie en "opnieuw" start een schone race.
- [ ] AI-auto's rijden rond zonder vast te lopen of de baan te verlaten.
- [ ] Geen console-errors; stabiele framerate (geen zichtbaar haperen) op telefoon.
- [ ] Screenshot + korte testnotitie bij de oplevering, niet alleen "taak klaar".

### M2 — Wapens en schade
VUUR-knop (groot, duim-bereikbaar, werkt tegelijk met sturen = multitouch),
projectielen, HP per auto, schade/rook/explosie-feedback, uitgeschakelde
auto respawnt of valt uit (keuze vastleggen in code + README), geld per kill.
AI schiet terug op hogere moeilijkheid of vanaf ronde 2 (balans in M3).
Lane: private code → Pally/Muse; balansconcept + QA-testgevallen → Kilo/OpenRouter.
Acceptatie:
- [ ] Schieten terwijl je stuurt werkt op telefoon (twee vingers tegelijk).
- [ ] Raken = zichtbare schade; auto op 0 HP wordt uitgeschakeld met duidelijke feedback.
- [ ] Kill levert geld op en HUD-saldo klopt; geen negatief saldo, geen dubbele beloning.
- [ ] Cooldown/ammo-regel voorkomt oneindig spam-schieten; regel staat in README.

### M3 — AI en tracks
AI die inhaalt, verdedigt, wapens gebruikt en fouten maakt (niet perfecte
treintjes); rubber-banding begrensd en gedocumenteerd. Minstens 3 tracks
(verschillende vorm/breedte), trackkeuze vóór de race, checkpoints tegen
afsnijden/valsspelen met lap-telling.
Lane: AI-gedrag concepten + trackontwerpen (tekst/coördinaten, geen code) →
Kilo/OpenRouter; implementatie private → Pally/Muse.
Acceptatie:
- [ ] 3 tracks speelbaar, elk 3 ronden zonder vastlopende AI.
- [ ] AI haalt in en wordt ingehaald; races zijn niet elke keer identiek.
- [ ] Lap telt alleen via checkpoints in volgorde (test: omkeren/afsnijden telt niet).
- [ ] Moeilijkheid voelt eerlijk: winnen kan, verliezen kan, geen onzichtbare boost.

### M4 — Shop, upgrades en Adversary
Tussen races: shop met upgrades (snelheid, pantser, wapen, banden/grip),
prijzengeld per positie, saldo en upgrades blijven bewaard (`localStorage`),
reset-knop. **Adversary**: één benoemde rivaal die per race sterker/agressiever
wordt en de speler opzoekt — de rode draad van de campagne.
Lane: shop/balans/economie-concept → Kilo/OpenRouter (open); code private → Pally/Muse.
Acceptatie:
- [ ] Geld verdienen → upgrade kopen → merkbaar effect in de volgende race.
- [ ] Saldo/upgrades overleven een reload; reset wist ze echt.
- [ ] Prijzen en prijzengeld in balans: niet na 1 race alles max, niet 10 races sparen voor level 1.
- [ ] Adversary is herkenbaar (naam/kleur/gedrag) en escaleert aantoonbaar per ontmoeting.

### M5 — Polish, geluid en QA
Geluid (motor, schot, botsing, finish; mute-knop, start pas na eerste touch),
trilfeedback waar ondersteund, deeltjes/schermschudden met mate, menu- en
pauzescherm, DPR-scherpe canvas, prestatiecheck op telefoon, volledige
QA-ronde (edge cases: app wisselen tijdens race, scherm draaien, multitouch
loslaten, reload midden in race).
Lane: QA-testlijsten + geluids-/polish-concepten → Kilo/OpenRouter; code private → Pally/Muse.
Acceptatie:
- [ ] Geluid aan/uit werkt, geen geluid vóór eerste interactie, geen audio-crash op iOS.
- [ ] Pauze/hervat en schermrotatie breken de race niet.
- [ ] QA-lijst volledig afgevinkt op echte telefoon, bevindingen gefixt of als issue genoteerd.
- [ ] Joris keurt een volledige speelsessie (menu → race → shop → race) als "speelbaar en leuk".

## Testaanpak telefoon

1. **Echt toestel, geen emulator** voor touch/multitouch/geluid: Joris' iPhone
   (Safari) is de maatstaf; Android alleen als er een toestel beschikbaar is.
2. Per milestone één vaste checklist (start, sturen beide helften, vuur+stuur
   tegelijk vanaf M2, 3 ronden, finish, opnieuw, reload, rotatie, app-wissel).
   Resultaat + screenshot/video terug in de taak, niet alleen "werkt".
3. Desktop (pijltjes + muis) alleen als snelle regressiecheck; telefoon beslist.
4. Pure logica (lap/checkpoint, positie, economie, schade) krijgt kleine
   node-tests zodra die functies los van DOM staan — groen vóór oplevering.
5. Niet publiceren onder speelbaar niveau: geen publieke link tot M1 op
   telefoon is goedgekeurd; daarna beslist Joris over delen/publiceren.

## Volgorde en blokkades

M1 → M2 → M3 → M4 → M5, geen milestone overslaan. Directe blokkades:
Pally herkoppelen (Joris) voor private bouwtaken; daglimieten van lanes tot
middernacht 26/27 dec. Tot dan alleen open concept/QA in de queue
(balans, tracks, testlijsten) zodat M1 direct kan starten zodra een
private lane terug is.
