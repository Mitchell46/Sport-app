# SPEC: Comeback, persoonlijke trainingsapp (PWA)

> Werktitel "Comeback", vrij te wijzigen.
> Dit document is de bron van waarheid voor de app. Het trainingsplan staat inhoudelijk in het document "Trainingsplan: fitter in 16 weken"; de programma-data in sectie 6 is daarvan de technische vertaling.

---

## 0. Startprompt voor Claude Code

Plak dit als eerste bericht in Claude Code, met dit bestand als `SPEC.md` in de root van de repository:

```
Lees SPEC.md volledig. Bouw de app in de bouwstappen uit sectie 13, één stap per keer.
Werkwijze per stap:
1. Geef eerst een kort voorstel: welke bestanden, welke keuzes, wat ik daarna kan testen.
2. Stel vragen in meerkeuzevorm als iets onduidelijk is. Doe geen aannames.
3. Wacht op mijn "Go" voordat je bouwt.
4. Bouw, test de acceptatiecriteria van die stap en meld het resultaat.
5. Stop en wacht op mijn akkoord voordat je aan de volgende stap begint.
Gebruik nergens em dashes, niet in code-commentaar en niet in UI-teksten.
```

---

## 1. Doel en context

Een persoonlijke trainingsapp voor één gebruiker die na een half jaar stilstand opnieuw begint. De app moet:

- het 16-weken programma begeleiden (nulmeting + 4 fases), opbouwend van 2 naar 3 trainingen per week;
- trainingen, hardloopsessies, lichaamsmetingen en voedingsgewoontes vastleggen;
- motiveren met cijfers en grafieken, persoonlijke records, een weekreeks met badges en mijlpalen met zelfgekozen beloningen;
- het risico op afhaken door drukte opvangen (flexibel weekdoel, Plan B-training, joker);
- data exporteren voor analyse door Claude (AI-advies) en als backup.

### Gebruiker en omgeving

| Kenmerk | Waarde |
| --- | --- |
| Toestel | Android-telefoon, Chrome |
| Installatie | PWA via GitHub Pages, op startscherm |
| Taal UI | Nederlands |
| Eenheden | kg, cm, km, minuten |
| Trainingslocatie | Thuis, mogelijk zonder (goed) bereik: app moet volledig offline werken |
| Materiaal | Olympic barbell + gewichten tot 100 kg, rek met pull-up bar (geen safety bars), EZ-bar, dumbbells, kabelmachine hoog/laag met koppelstukken, verstelbare bank, sit-up rugsteun, kettlebell 16 kg |

---

## 2. Productprincipes

1. **Snel loggen in de garage.** Grote knoppen (min. 48 px), één hand, steppers (+/-) in plaats van toetsenbord waar mogelijk, vorige waarden vooraf ingevuld.
2. **Kalender is geen rechter.** Fases en weken schuiven op met voltooide trainingen, niet met datums. Een gemiste week is nooit een "fail".
3. **Positief framen.** Geen rode kruizen of "gemist" in de UI. Laat zien wat wel gelukt is.
4. **Data blijft van de gebruiker.** Alles lokaal, geen account, geen server. Export altijd beschikbaar.
5. **Geen afhankelijkheden van buitenaf.** Geen CDN, geen frameworks, geen build-stap. Alles werkt offline.

---

## 3. Techniek en architectuur

### 3.1 Stack

- Vanilla HTML, CSS en JavaScript (ES modules via `<script type="module">`).
- Geen build-stap, geen npm-runtime-dependencies. Node mag alleen gebruikt worden voor tests (`node --test`).
- Grafieken als eigen inline SVG (geen chartbibliotheek), zodat alles offline en licht blijft.
- PWA: `manifest.webmanifest` + service worker (`sw.js`) met cache-first strategie en versienummer.

### 3.2 Bestandsstructuur

```
/
├── index.html
├── manifest.webmanifest
├── sw.js
├── SPEC.md
├── css/
│   └── app.css
├── js/
│   ├── app.js          # init, router (hash-based), registratie service worker
│   ├── store.js        # opslag, schema-versie, migraties, backup import/export
│   ├── program.js      # programma-data (sectie 6), alleen data, geen logica
│   ├── logic.js        # pure functies: weken, weekdoel, reeks, fasevoortgang, progressie, records, mijlpalen
│   ├── charts.js       # SVG-grafieken
│   ├── timer.js        # rusttimer en finisher-timers (EMOM/AMRAP), tijdstempel-gebaseerd
│   ├── export.js       # AI-export en backup
│   └── views/
│       ├── today.js
│       ├── workout.js
│       ├── run.js
│       ├── measure.js
│       ├── progress.js
│       ├── milestones.js
│       ├── history.js
│       └── settings.js
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   └── icon-maskable-512.png
└── tests/
    └── logic.test.js   # node --test
```

### 3.3 Opslag

- `localStorage`, één sleutel `comeback:data`, met daarin één JSON-object (sectie 4). Datavolume blijft ruim onder 1 MB.
- Bij opstarten `navigator.storage.persist()` aanroepen, zodat Chrome de data niet automatisch opruimt. Resultaat tonen in Instellingen.
- Elk object heeft `schemaVersion`. `store.js` bevat een migratiefunctie per versie-ophoging.
- Alle schrijfacties via `store.js` (nooit direct `localStorage` vanuit views).
- Waarschuwing in Instellingen: data verdwijnt als de app wordt verwijderd of Chrome-sitegegevens worden gewist. Backup-herinnering: zie 10.2.

### 3.4 Routing en schermen

Hash-router (`#/today`, `#/workout/:sessionId`, `#/run/:sessionId`, `#/measure`, `#/progress`, `#/milestones`, `#/history`, `#/settings`). Onderaan een vaste tabbalk met 5 tabs: Vandaag, Voortgang, Meten, Mijlpalen, Meer (Geschiedenis + Instellingen).

### 3.5 Tijd en weken

- Tijdzone: lokale tijd van het toestel (Europe/Amsterdam).
- Een week is een ISO-week: maandag 00:00 tot en met zondag 23:59.
- Datums opslaan als ISO-string (`2026-12-21T19:05:00+01:00` voor tijdstippen, `2026-12-21` voor dagen).

---

## 4. Datamodel

```jsonc
{
  "schemaVersion": 1,
  "settings": {
    "startDate": "2026-12-21",            // datum nulmeting / start week 0
    "hasSafetyBars": false,               // true: barbell bench press wordt aangeboden in fase 3 en 4
    "kettlebellKg": [16],
    "dumbbellMinKg": 0.25,                // verstelbare dumbbells, per dumbbell
    "dumbbellMaxKg": 20,
    "dumbbellStepsKg": { "small": 0.5, "medium": 1, "large": 2 },   // stap per spiergroep, zie 5.5
    "barbellKg": 20,
    "smallestPlateKg": 1.25,
    "cableStackSteps": [],                // optioneel: gewichten per plaat van de kabelmachine
    "theme": "dark",
    "lastBackupAt": null,
    "persistGranted": null
  },
  "progress": {
    "currentPhase": 0,                    // 0 = nulmeting, 1 t/m 4 = fases, 5 = afgerond
    "phaseStartedAt": { "0": "2026-12-21" },
    "jokers": { "1": null, "2": null, "3": null, "4": null },   // ISO-week waarop de joker is ingezet, bv. "2027-W03"
    "manualOverrides": []                 // log van handmatige fasewissels
  },
  "sessions": [
    {
      "id": "uuid",
      "date": "2026-12-22T19:05:00+01:00",
      "phase": 1,
      "workoutId": "p1_A",                // of "p2_RUN", "planB", "test", "active"
      "kind": "strength",                 // strength | run | planB | test | active
      "status": "completed",              // completed | partial | in_progress
      "durationMin": 48,
      "feeling": 4,                       // 1 t/m 5, optioneel
      "note": "",
      "exercises": [
        {
          "exerciseId": "goblet_squat",
          "sets": [
            { "weightKg": 16, "reps": 10, "durationSec": null, "rir": 3, "done": true }
          ]
        }
      ],
      "finisher": { "type": "emom", "rounds": 8, "note": "" },
      "run": {
        "planRef": "p1_run_w1",
        "completedAsPlanned": true,       // "Volgens plan gelukt?" ja/deels
        "totalMin": 15,                   // overgenomen van het Samsung-horloge
        "distanceKm": 1.9,                // overgenomen van het horloge
        "paceMinPerKm": 7.9,              // overgenomen van het horloge (vooraf berekend uit duur/afstand, aanpasbaar)
        "longestContinuousMin": 15,       // afgeleid uit het plan als completedAsPlanned, anders handmatig
        "painFlag": false                 // stoplicht-regel, zie 5.3
      }
    }
  ],
  "measurements": [
    { "id": "uuid", "date": "2026-12-21", "weightKg": 88.4, "waistCm": 98.0, "note": "" }
  ],
  "tests": [
    {
      "id": "uuid", "date": "2026-12-21", "label": "nulmeting",   // nulmeting | hertest | eindtest
      "pushUps": 18, "plankSec": 60, "gobletSquat16": 20,
      "deadHangSec": 35, "pullUps": 2, "run1kmSec": 330
    }
  ],
  "habits": {
    "2026-12-22": { "observe": true, "protein": true }       // per dag: habitId -> true/false
  },
  "milestones": {
    "eerste_training": { "achievedAt": "2026-12-22", "seen": true }
  },
  "rewards": {
    "fase1_klaar": "Nieuwe hardloopsokken"
  },
  "records": {
    "goblet_squat": { "maxWeightKg": 16, "maxRepsAtWeight": { "16": 12 }, "bestE1rm": 22.4, "updatedAt": "..." }
  }
}
```

Records mogen ook berekend worden uit `sessions` in plaats van opgeslagen; kies wat eenvoudiger te testen is en leg de keuze vast in een commentaar in `logic.js`.

---

## 5. Kernbegrippen en regels

### 5.1 Weekdoel

- Weekdoel = `sessionsPerWeek` van de fase die actief was op maandag van die week (fase 1: 2, fase 2 t/m 4: 3).
- Tellen mee: sessies met `kind` strength, run en test met `status` completed of partial.
- `planB` telt mee, maximaal 1 per week.
- `active` (actief met het gezin, wandelen, fietsen) telt **niet** mee voor het weekdoel, wel zichtbaar in geschiedenis en kalender.
- Week 0 (nulmeting) heeft weekdoel 1: de testsessie.

### 5.2 Weekreeks (streak)

- Reeks = aantal opeenvolgende afgesloten ISO-weken waarin het weekdoel gehaald is of een joker is ingezet.
- De lopende week breekt de reeks nooit; die telt pas mee als hij gehaald is of afgelopen.
- Joker: 1 per fase. Als een week eindigt zonder gehaald weekdoel en de joker van die fase is nog vrij, toont de app bij de volgende opening: "Vorige week liep anders. Joker inzetten zodat je reeks blijft staan?" (Ja / Nee).
- Reeks-badges bij 4, 8, 12 en 16 weken.

### 5.3 Fasevoortgang

| Fase | Naam | Trainingen per week | Trainingen nodig om door te gaan |
| --- | --- | --- | --- |
| 0 | Nulmeting | 1 | Nulmeting ingevuld |
| 1 | Opstarten | 2 | 8 |
| 2 | Ritme | 3 | 12 |
| 3 | Opbouwen | 3 | 12 (inclusief hertest) |
| 4 | Doorpakken | 3 | 12 (inclusief eindtest) |

- De poort is het aantal voltooide trainingen in de fase (Plan B telt mee). Bij het halen verschijnt een felicitatiescherm met de mijlpaal, de beloning die de gebruiker koos en de nieuwe fase.
- Het loopdoel van een fase (fase 1: 20 min non-stop, fase 2: 5 km, fase 4: 7,5 km en 5 km sneller) is gewenst maar niet blokkerend. Niet gehaald? Dan stelt de app voor de laatste loopweek te herhalen in de volgende fase.
- Stoplicht-regel hardlopen: het logformulier vraagt na elke loopsessie (en bij de volgende opening van de app) "Pijn aan scheenbeen, achillespees of kuit, ook de ochtend erna?" Bij "ja" herhaalt de volgende loopsessie dezelfde loopweek in plaats van verder op te bouwen. Dit wordt per sessie opgeslagen als `run.painFlag`.
- Week binnen fase (voor de loopplannen en week-specifieke inhoud):
  - Fase 1: `weekInPhase = floor(voltooideSessiesInFase / 2) + 1`, maximaal 4.
  - Fase 2 t/m 4: `loopWeek = voltooideLoopsessiesInFase + 1`, maximaal 4. `krachtWeek = floor(voltooideKrachtsessiesInFase / 2) + 1`, maximaal 4.
- Handmatig fase vooruit of terug zetten kan in Instellingen, met bevestiging. Wordt gelogd in `manualOverrides`.

### 5.4 Volgende training voorstellen

- Fase 1: A en B wisselen af. De loopblok-instructie hoort bij elke sessie (na de kracht).
- Fase 2 t/m 4: voorstel in de volgorde A, B, Loop, maar de gebruiker kiest vrij uit de drie. Toon welke deze week al gedaan zijn.
- Fase 3, krachtweek 4: Kracht A wordt vervangen door de hertest. Fase 4, week 4: lichtere week (alle sets op 2) en de eindtest.

### 5.5 Progressie-advies (dubbele progressie)

Per oefening, bij het openen van de training:

1. Zoek de laatste voltooide sessie met deze oefening.
2. Als alle werksets de bovenkant van het herhalingsbereik haalden: stel het volgende gewicht voor volgens `increment` (zie 6.1) en zet het doel op de onderkant van het bereik.
3. Anders: zelfde gewicht, doel = vorige herhalingen + 1 bij de set met de minste herhalingen.
4. Toon: "Vorige keer: 16 kg x 12, 12" en "Voorstel: 20 kg x 8".
5. Increments:
   - `barbell_lower`: +5 kg
   - `barbell_upper`: +2,5 kg
   - Dumbbells (verstelbaar, 0,25 tot 20 kg per dumbbell), stap per spiergroep:
     - `dumbbell_small`: +0,5 kg per dumbbell (schouders, armen)
     - `dumbbell_medium`: +1 kg per dumbbell (borst, rug)
     - `dumbbell_large`: +2 kg per dumbbell (benen, heupen, carries)
     - Stappen instelbaar in Instellingen (`settings.dumbbellStepsKg`).
     - Voorstel komt nooit boven `dumbbellMaxKg` (20 kg). Op 20 kg met alle sets bovenaan het bereik: advies "Langzamer zakken (3 s), pauze onderin, of over naar de barbell-variant" (bijv. db_rdl naar bb_rdl, goblet_squat naar bb_back_squat).
   - `cable`: volgende waarde uit `cableStackSteps`, anders "1 plaat zwaarder"
   - `kettlebell_fixed`: gewicht blijft; advies "3 seconden zakken" of "meer herhalingen"
   - `bodyweight`: +1 herhaling per set
   - `time`: +5 seconden per set
6. Bij twee sessies op rij met minder herhalingen dan de keer ervoor: toon de tip "Lichtere week overwegen: 2 sets per oefening."

### 5.6 Persoonlijke records

- `weight_reps`: zwaarste gewicht ooit (bij ten minste 1 herhaling), meeste herhalingen op een bepaald gewicht, beste geschatte 1RM (Epley: `w * (1 + reps / 30)`).
- `reps` (lichaamsgewicht): meeste herhalingen in één set.
- `time`: langste tijd.
- Hardlopen: langste aaneengesloten looptijd, langste afstand, snelste gemiddelde tempo bij minstens 3 km, snelste 1 km (uit tests).
- Testonderdelen: beter dan alle eerdere tests.
- Nieuw record: direct na de set een korte melding ("Nieuw record: goblet squat 16 kg x 13") met lichte trilling (`navigator.vibrate(50)`), en badge op het Voortgang-scherm.

### 5.7 Gewoontes

- Actieve gewoontes stapelen: fase N heeft de gewoontes van fase 1 t/m N.
- Per dag per gewoonte: ja / nee (standaard leeg). Invoer op het Vandaag-scherm, ook achteraf voor de afgelopen 7 dagen.
- Weekscore per gewoonte: aantal ja-dagen. Doel: 5 van 7. Gehaald: vinkje in de weekoverzichten.

---

## 6. Programma-data (`js/program.js`)

`program.js` exporteert alleen data. Teksten zijn exact zoals in de UI moeten verschijnen.

### 6.1 Oefeningenbibliotheek

| id | Naam | type | increment | perSide | Technische aandachtspunten (cues) |
| --- | --- | --- | --- | --- | --- |
| goblet_squat | Goblet squat | weight_reps | dumbbell_large | nee | Gewicht tegen je borst; zak tussen je knieën; hielen aan de grond |
| db_bench | Dumbbell bench press | weight_reps | dumbbell_medium | nee | Schouderbladen samen; ellebogen 45 graden; gecontroleerd zakken |
| bb_bench | Barbell bench press | weight_reps | barbell_upper | nee | Alleen met safety bars; voeten plat; stang naar onderkant borst |
| lat_pulldown | Lat pulldown | weight_reps | cable | nee | Borst omhoog; trek naar je sleutelbeen; niet zwaaien |
| db_rdl | Romanian deadlift (dumbbells) | weight_reps | dumbbell_large | nee | Heupen naar achter; rug recht; gewicht langs je benen |
| bb_rdl | Romanian deadlift (barbell) | weight_reps | barbell_lower | nee | Heupen naar achter; stang langs je benen; stop als je rug wil ronden |
| plank | Plank | time | time | nee | Rechte lijn van hoofd tot hielen; billen en buik aanspannen |
| reverse_lunge | Reverse lunge (dumbbells) | weight_reps | dumbbell_large | ja | Grote stap achteruit; voorste knie boven je voet |
| db_row | Eenarmige dumbbell row | weight_reps | dumbbell_medium | ja | Steun op bank; trek naar je heup; rug plat |
| db_shoulder_press | Dumbbell shoulder press | weight_reps | dumbbell_small | nee | Bank rechtop; niet hol trekken; volledig strekken |
| kb_swing | Kettlebell swing | weight_reps | kettlebell_fixed | nee | Kracht uit je heupen, niet uit je armen; plank bovenin |
| face_pull | Face pull (touw) | weight_reps | cable | nee | Kabel hoog; trek naar je voorhoofd; ellebogen hoog |
| dead_bug | Dead bug | reps | bodyweight | ja | Onderrug blijft tegen de grond; langzaam |
| cable_crunch | Cable crunch (touw) | weight_reps | cable | nee | Krul je romp; heupen blijven stil |
| farmer_carry | Farmer carry | time | time | nee | Rechtop lopen; schouders laag; zware dumbbells (gewicht loggen, verhogen per 2 kg als 30 s makkelijk gaat) |
| bulgarian_split_squat | Bulgarian split squat | weight_reps | dumbbell_large | ja | Achtervoet op bank; zak recht naar beneden |
| pullup_negative | Pull-up negative | reps | bodyweight | nee | Spring of stap omhoog; zak in 5 seconden |
| pullup | Pull-up | reps | bodyweight | nee | Volledig hangen; kin boven de stang; niet zwaaien |
| incline_db_press | Incline dumbbell press | weight_reps | dumbbell_medium | nee | Bank op 30 tot 45 graden; ellebogen 45 graden |
| seated_cable_row | Seated cable row | weight_reps | cable | nee | Kabel laag; borst omhoog; schouderbladen naar achter |
| hanging_knee_raise | Hanging knee raise | reps | bodyweight | nee | Knieën naar je borst; niet zwaaien |
| bb_back_squat | Barbell back squat | weight_reps | barbell_lower | nee | Zonder safety bars nooit tot falen; oefen de bail; borst omhoog |
| situp_weighted | Sit-up op rugsteun | weight_reps | dumbbell_medium | nee | Gecontroleerd; gewicht tegen borst als het makkelijk wordt (0 kg toegestaan) |
| deadlift | Deadlift | weight_reps | barbell_lower | nee | Stang tegen je schenen; rug recht; duw de vloer weg |
| bb_ohp | Staande overhead press | weight_reps | barbell_upper | nee | Billen en buik aan; hoofd door je armen bovenin |
| bb_row | Barbell row | weight_reps | barbell_upper | nee | Romp 45 graden; trek naar je navel |
| walking_lunge | Walking lunge (dumbbells) | weight_reps | dumbbell_large | ja | Rechtop; achterste knie richting de grond |
| ez_curl | EZ-bar curl | weight_reps | barbell_upper | nee | Ellebogen stil langs je lichaam |
| triceps_pushdown | Triceps pushdown | weight_reps | cable | nee | Ellebogen vast; volledig strekken |
| bb_hip_thrust | Barbell hip thrust | weight_reps | barbell_lower | nee | Bovenrug tegen de bank; kin in; billen aanspannen bovenin |
| push_up | Push-up | reps | bodyweight | nee | Rechte lijn; borst bijna op de grond |

`goblet_squat` wordt in fase 1 met de kettlebell van 16 kg gedaan (gewicht vast, progressie via herhalingen en tempo). Vanaf fase 2 mag de gebruiker per sessie kiezen tussen kettlebell en dumbbell; bij dumbbell geldt `dumbbell_large`.

`bb_bench` wordt alleen aangeboden als `settings.hasSafetyBars === true`, als vervanger van `db_bench` in fase 3 en 4 (gebruiker kiest).

### 6.2 Trainingen per fase

Notatie: `sets x [min, max]`, rust in seconden. `ps` = per kant. `max-1` = zoveel mogelijk min 1 herhaling. Tijd-oefeningen in seconden.

**Fase 0: nulmeting (`test`)**

Testonderdelen en invoervelden: gewicht (kg), buikomtrek (cm), push-ups (max), plank (sec), goblet squat 16 kg (max), dead hang (sec), pull-ups (max), 1 km (mm:ss, stevig maar niet maximaal). Plus instructie: gewicht 3 ochtenden meten, app neemt het gemiddelde. Gewoonte: `observe`.

**Fase 1: Opstarten (2x per week, RIR 3, loopblok na de kracht)**

| Workout | Oefeningen |
| --- | --- |
| p1_A | goblet_squat 2x[8,12] 90; db_bench 2x[8,12] 90; lat_pulldown 2x[10,12] 90; db_rdl 2x[8,12] 90; plank 2x[20,40]s 60 |
| p1_B | reverse_lunge 2x[8,10] ps 90; db_row 2x[10,12] ps 60; db_shoulder_press 2x[8,12] 90; kb_swing 2x[15,15] 60; face_pull 2x[12,15] 60; dead_bug 2x[8,8] ps 60 |

Loopblok fase 1 (na kracht, `weekInPhase`):

| Week | Plan |
| --- | --- |
| 1 | 15 min non-stop. Ging het zwaar ("deels" gelogd)? Dan toont week 2 eerst het alternatief 3 x (6 min hardlopen, 1 min wandelen) |
| 2 | 20 min non-stop |
| 3 | 20 min non-stop |
| 4 | 25 min non-stop |

Achtergrond: de gebruiker liep in augustus/september 2026 nog 7,5 km non-stop. Het schema start daarom direct non-stop en bouwt afstand stapsgewijs op, omdat pezen, botten en kuiten langzamer herstellen dan conditie.

Loopdoel fase 1: 20 minuten non-stop.

**Fase 2: Ritme (3x per week: A, B, Loop; RIR 2)**

| Workout | Oefeningen |
| --- | --- |
| p2_A | goblet_squat 3x[8,12] 90; db_bench 3x[8,12] 90; lat_pulldown 3x[8,12] 90; bb_rdl 3x[8,10] 120; cable_crunch 3x[12,15] 60; farmer_carry 3x[30,30]s 60 |
| p2_B | bulgarian_split_squat 3x[8,10] ps 90; pullup_negative 3x[3,5] 120; incline_db_press 3x[8,12] 90; seated_cable_row 3x[10,12] 90; kb_swing 3x[15,20] 60; hanging_knee_raise 3x[8,12] 60 |

p2_RUN (praattempo, eerste 5 minuten rustig inlopen):

| Loopweek | Plan |
| --- | --- |
| 1 | 4 km |
| 2 | 5 km |
| 3 | 5 km |
| 4 | 6 km |

Loopdoel fase 2: 5 km.

**Fase 3: Opbouwen (3x per week: A, B, Loop; RIR 2)**

| Workout | Oefeningen |
| --- | --- |
| p3_A | bb_back_squat 3x[6,8] 150 (veiligheidsmelding); db_bench 3x[6,10] 120 (of bb_bench met safety bars); pullup 3x max-1 120 (aanvullen met negatives tot 5); bb_rdl 3x[8,8] 120; situp_weighted 3x[10,15] 60 |
| p3_B | deadlift 3x[5,5] 150; bb_ohp 3x[6,8] 120; bb_row 3x[8,10] 90; walking_lunge 3x[10,10] ps 90; ez_curl 2x[10,12] 60 + triceps_pushdown 2x[10,12] 60 als superset; plank 2x[45,60]s 60 |

p3_RUN:

| Loopweek | Plan |
| --- | --- |
| 1 | 6 km |
| 2 | 5 km, met 4 x (3 min iets sneller, 2 min rustig) |
| 3 | 7 km |
| 4 | Hertest 1 km, daarna 4 km rustig |

Krachtweek 4: p3_A wordt vervangen door de hertest (zelfde onderdelen als de nulmeting). Fase 3 heeft geen apart loopdoel.

**Fase 4: Doorpakken (3x per week: A, B, Loop; RIR 1 tot 2, maar bb_back_squat altijd minimaal RIR 2 zolang er geen safety bars zijn; week 4 lichter)**

| Workout | Oefeningen |
| --- | --- |
| p4_A | bb_back_squat 4x[5,8] 150; db_bench 4x[6,8] 120 (of bb_bench); pullup 4x max-1 120 (met gewicht als 3x8 lukt); bb_hip_thrust 3x[8,10] 90; finisher EMOM 8 min: even minuten 12 kb_swing, oneven minuten 8 goblet_squat |
| p4_B | deadlift 3x[3,5] 180; bb_ohp 4x[5,8] 120; seated_cable_row 3x[8,10] 90; bulgarian_split_squat 3x[8,8] ps 90; ez_curl 3x[10,10] 60 + triceps_pushdown 3x[10,10] 60 als superset; finisher AMRAP 8 min: 5 pullup (of pullup_negative), 10 push_up, 15 kb_swing |

p4_RUN:

| Loopweek | Plan |
| --- | --- |
| 1 | 7,5 km |
| 2 | 5 km in een stevig, gelijkmatig tempo |
| 3 | 8 km |
| 4 | 5 km op tijd |

Krachtweek 4: alle sets naar 2, plus eindtest. Loopdoelen fase 4: 7,5 km en een 5 km sneller dan de eerste 5 km (fase 2).

**Plan B (15 min, max 1x per week mee voor weekdoel)**

Optie 1, circuit: 3 rondes van goblet_squat 10, push_up 8 tot 10, kb_swing 15, db_row 8 ps, plank 30 s; 60 s rust tussen rondes. Log: aantal rondes voltooid.
Optie 2, loopje: 15 minuten rustig hardlopen.

**Actieve dag (`active`)**: snelle invoer "Actief met het gezin" (wandelen, fietsen, spelen) met duur. Telt niet voor weekdoel, wel voor kalender en badge "Actief gezin" bij 5 keer.

### 6.3 Voedingsgewoontes

| id | Vanaf fase | Label | Uitleg in app |
| --- | --- | --- | --- |
| observe | 0 | Observeren | Schrijf op wat je eet en drinkt, verander nog niets |
| protein | 1 | Eiwit bij elke maaltijd | Een handpalm vlees, vis, eieren, kwark, skyr of peulvruchten bij elke maaltijd |
| veggies | 2 | Groente bij lunch en diner | Half bord groente bij het diner, iets erbij bij de lunch |
| drinks | 3 | Doordeweeks geen suikerdrank of alcohol | Water, koffie, thee of light; weekend is vrij |
| kitchen | 4 | Keuken dicht na het avondeten | Wel trek? Een vaste eiwitrijke snack, zoals kwark |

`observe` is alleen actief in fase 0. Vanaf fase 1 stapelen protein, veggies, drinks en kitchen.

---

## 7. Mijlpalen en badges

| id | Naam | Voorwaarde |
| --- | --- | --- |
| nulmeting | Nulmeting vastgelegd | Eerste test met label nulmeting opgeslagen |
| eerste_training | Eerste training | Eerste sessie strength of planB completed |
| eerste_volle_week | Eerste volle week | Eerste ISO-week met weekdoel gehaald |
| eerste_record | Eerste record | Eerste nieuw persoonlijk record na de nulmeting |
| eerste_verhoging | Zwaarder dan ooit | Eerste keer dat een voorgesteld hoger gewicht gelogd is |
| fase1_klaar | Fase 1 voltooid | 8 trainingen in fase 1 |
| run_20min | 20 minuten non-stop | Run met longestContinuousMin >= 20 |
| fase2_klaar | Fase 2 voltooid | 12 trainingen in fase 2 (20 totaal) |
| eerste_pullup | Eerste pull-up | Set pullup met reps >= 1, of test pullUps >= 1 terwijl nulmeting 0 was |
| hertest_beter | Hertest beter | Hertest beter dan nulmeting op minstens 4 van 6 onderdelen (push-ups, plank, goblet squat, dead hang, pull-ups, 1 km) |
| run_7_5km | Terug op je oude niveau | distanceKm >= 7,5 |
| run_5km_sneller | 5 km sneller | Run met distanceKm >= 5 en totalMin kleiner dan de eerste run met distanceKm >= 5 |
| fase3_klaar | Fase 3 voltooid | 12 trainingen in fase 3 |
| run_5km | 5 km | distanceKm >= 5 |
| programma_klaar | Programma voltooid | 12 trainingen in fase 4 |
| streak_4, streak_8, streak_12, streak_16 | Reeks van N weken | Weekreeks bereikt N |
| trainingen_10, trainingen_25, trainingen_50 | N trainingen | Totaal voltooide trainingen (excl. active) |
| gewoonte_week | Gewoonteweek | Een week met alle actieve gewoontes op 5/7 of beter |
| actief_gezin | Actief gezin | 5 keer een actieve dag gelogd |

- Badges die nog niet gehaald zijn: zichtbaar maar gedimd, met voorwaarde.
- Bij de fasemijlpalen (fase1_klaar t/m programma_klaar) en de loopdoelen kan de gebruiker vooraf een beloning invullen (`rewards`). Bij het halen toont het felicitatiescherm die beloning groot.
- Standaardsuggestie bij `fase2_klaar`: "Safety bars of spotter arms voor het rek".

---

## 8. Schermen

### 8.1 Vandaag (startscherm)

- Kop: fase en week ("Fase 1 Opstarten, week 2").
- Weekdoel als ring of balk: "1 van 2 trainingen deze week". Gehaald: positieve melding.
- Weekreeks met vlammetje of vergelijkbaar icoon en getal.
- Kaart "Volgende training" met grote startknop, plus keuze uit de andere workouts van de fase.
- Knop "Plan B (15 min)" altijd zichtbaar, met uitleg dat deze meetelt (max 1 per week). Als het weekdoel nog niet gehaald is en het donderdag of later is: kaart "Drukke week? Plan B telt mee."
- Gewoontes van vandaag: per gewoonte een ja/nee-toggle.
- Snelle invoer: "Gewicht vandaag", "Actief met het gezin".
- Voortgang naar volgende mijlpaal ("Nog 3 trainingen tot Fase 1 voltooid").

### 8.2 Trainingsmodus

- Lijst oefeningen, per oefening: naam, cues (inklapbaar), "Vorige keer" en "Voorstel".
- Per set een rij met gewicht- en herhalingsstepper (vooraf gevuld met het voorstel) en een afvinkknop.
- Na afvinken start automatisch de rusttimer (rusttijd uit het programma, aan te passen met +15/-15 s).
- Rusttimer gebaseerd op tijdstempels (`Date.now()`), zodat hij klopt na schermvergrendeling. Trilling + korte toon bij afloop.
- Scherm aan houden met de Screen Wake Lock API tijdens een training.
- Fase 1: na de laatste oefening volgt het loopblok (schema tonen en loggen, zie 8.3).
- Finishers: EMOM-timer met minuut-signaal; AMRAP-timer met rondeteller.
- Veiligheidsmelding bij bb_back_squat (eerste keer per sessie): "Zonder safety bars: nooit tot falen. Ken je de bail?"
- Afronden: duur, gevoel (1 tot 5), notitie. Daarna samenvatting met records en mijlpalen.
- Een onderbroken training blijft bewaard (`in_progress`) en kan hervat worden.

### 8.3 Loopsessie (zonder timer)

Het hardlopen zelf wordt gemeten met het Samsung-horloge (Galaxy Watch Ultra). De app heeft **geen** looptimer.

- Toont het loopschema van deze loopweek als referentie, groot en leesbaar, zodat het op het horloge ingesteld kan worden. Voorbeeld: "Week 6: 5 km in praattempo".
- Knop "Loopsessie loggen" met een kort formulier:
  - Volgens plan gelukt? (ja / deels)
  - Duur (min), afstand (km) en gemiddeld tempo (min/km), overgenomen van het horloge. Tempo wordt vooraf berekend uit duur en afstand en is aanpasbaar.
  - Gevoel (1 tot 5) en notitie, optioneel.
- `longestContinuousMin` wordt afgeleid uit het plan als het volgens plan gelukt is (bijv. 20 bij "20 min non-stop"; bij een afstandsplan gelijk aan de duur). Bij "deels" vraagt de app: "Langste stuk non-stop hardgelopen (min)?" Dit veld is nodig voor de mijlpaal van 20 minuten.
- Fase 1: na de laatste krachtoefening toont de app het loopblok van die week en daarna het logformulier, binnen dezelfde sessie.

### 8.4 Meten

- Invoer gewicht (1 decimaal) en buikomtrek (cm). Herinnering in Vandaag als buikomtrek langer dan 14 dagen niet gemeten is.
- Test-invoer (nulmeting, hertest, eindtest) met vergelijking naar eerdere tests: per onderdeel pijltje omhoog of gelijk.

### 8.5 Voortgang

Grafieken (eigen SVG, sectie 12):

1. Gewicht: losse metingen als punten, weekgemiddelde als lijn.
2. Buikomtrek: lijn.
3. Kracht per oefening: kies een oefening, toon beste set per sessie (gewicht) en geschatte 1RM.
4. Hardlopen: langste aaneengesloten looptijd per sessie en gemiddeld tempo (min/km) per sessie.
5. Trainingen per week: staafjes met het weekdoel als referentielijn.
6. Gewoontes: per week per gewoonte het aantal ja-dagen.

Plus een lijst "Persoonlijke records" en een kaart "Sinds de start": kg verschil (weekgemiddelde), cm verschil, aantal trainingen, totaal gelopen minuten.

### 8.6 Mijlpalen

- Overzicht per fase met poort en status.
- Badges-raster (gehaald / nog te halen).
- Beloningen invullen per mijlpaal.

### 8.7 Geschiedenis

- Kalenderweergave per maand met icoon per sessietype.
- Lijst van sessies, openen, bewerken en verwijderen (met bevestiging).

### 8.8 Instellingen

- Startdatum, materiaal (dumbbellgewichten, safety bars ja/nee, kabelplaten).
- Fase handmatig wijzigen.
- Backup exporteren en importeren.
- AI-export.
- Opslagstatus (persistent ja/nee) en laatste backupdatum.
- Thema licht/donker.
- Alle data wissen (dubbele bevestiging, eerst backup aanbieden).

---

## 9. AI-export (analyse en advies door Claude)

Doel: af en toe (bijvoorbeeld elke 4 weken) data exporteren en in Claude plakken of uploaden voor analyse en advies.

### 9.1 Gedrag

- Knop "Exporteer voor Claude" in Voortgang en Instellingen.
- Keuze periode: laatste 4 weken / huidige fase / alles.
- Genereert één Markdown-tekst. Uitvoer via:
  1. `navigator.share` met het bestand `comeback-export-JJJJ-MM-DD.md` (Android-deelmenu, bijvoorbeeld direct naar de Claude-app);
  2. fallback: kopiëren naar klembord;
  3. fallback: downloaden als `.md`.
- Compact: tabellen in plaats van ruwe JSON, zodat het in één bericht past.

### 9.2 Inhoud van de export

```markdown
# Comeback trainingsexport (periode: <van> t/m <tot>)

## Vraag aan Claude
Je bent mijn sportcoach. Analyseer mijn trainingsdata hieronder en geef:
1. Wat goed gaat (met cijfers).
2. Waar ik stagneer of risico loop (te weinig progressie, te veel tegelijk, overbelasting).
3. Concrete aanpassingen voor de komende 4 weken, binnen mijn materiaal en het weekdoel.
4. Eén voedingsadvies dat past bij mijn huidige gewoonte.
Als iets onduidelijk is, stel eerst vragen in meerkeuzevorm. Gebruik geen em dashes.

## Context
- Doel: fitter, minder vet, 2 tot 5 kg afvallen, meer spiermassa.
- Programma: 16 weken, nulmeting + 4 fases. Nu: fase <n> <naam>, week <x>.
- Weekdoel: <n> trainingen. Plan B (15 min) telt max 1x per week mee.
- Materiaal: <uit settings>. Safety bars: <ja/nee>.
- Actieve voedingsgewoontes: <lijst>.

## Samenvatting
| Meting | Start | Nu | Verschil |
| Gewicht (weekgemiddelde, kg) | ... |
| Buikomtrek (cm) | ... |
| Trainingen totaal / in periode | ... |
| Weekreeks | ... |

## Weken
| ISO-week | Fase | Trainingen / doel | Plan B | Joker | Gewoontes (ja-dagen per gewoonte) | Gewicht gem. |

## Kracht (beste set per sessie)
| Datum | Oefening | Gewicht x herhalingen (alle sets) | RIR | Voorstel gevolgd? |

## Hardlopen
| Datum | Plan | Volgens plan | Langste non-stop (min) | Duur (min) | Afstand (km) | Tempo (min/km) | Gevoel |

## Tests
| Onderdeel | Nulmeting | Hertest | Eindtest |

## Persoonlijke records en mijlpalen in deze periode
- ...

## Notities bij trainingen
- <datum>: <notitie>
```

---

## 10. Backup

### 10.1 Export en import

- Export: JSON-bestand `comeback-backup-JJJJ-MM-DD.json` met `{ "app": "comeback", "schemaVersion": n, "exportedAt": "...", "data": { ... } }`, via `navigator.share` (bestand) of download.
- Import: bestand kiezen, valideren (app-naam, schemaVersion, verplichte velden), migreren indien nodig, voorbeeld tonen ("142 sessies, 38 metingen, laatste sessie 12 maart") en pas na bevestiging vervangen.
- Na succesvolle export: `settings.lastBackupAt` bijwerken.

### 10.2 Herinnering

Als `lastBackupAt` leeg is of ouder dan 30 dagen: niet-opdringerige kaart op Vandaag "Maak een backup van je voortgang" met directe exportknop. Wegklikken stelt 7 dagen uit.

---

## 11. Vormgeving en UX

- Donker thema als standaard (garage, avond), licht thema optioneel.
- Eén accentkleur voor primaire acties en gehaalde doelen; status in tekst en iconen, niet alleen kleur.
- Systeemlettertype (`system-ui`), cijfers met `font-variant-numeric: tabular-nums`.
- Steppers voor gewicht (stap = kleinste increment) en herhalingen (stap 1). Lang indrukken versnelt.
- Positieve microcopy, kort en in je-vorm. Voorbeelden: "Lekker bezig, week gehaald.", "Druk? Plan B telt ook.", "Nieuw record!".
- Toegankelijk: contrast minimaal WCAG AA, `aria-label` op iconknoppen, focusstijlen zichtbaar.
- Geen em dashes in UI-teksten.

---

## 12. Grafieken (`js/charts.js`)

- Eigen functies die een SVG-string of element teruggeven: `lineChart`, `barChart`, `dotsWithAverage`.
- Schalen automatisch met nette tikwaarden, assen met eenheid, datums als "12 jan".
- Responsief: `viewBox` en `width: 100%`.
- Tik op een punt toont waarde en datum.
- Lege toestand: korte tekst "Nog geen data. Log je eerste <x> om dit te zien."

---

## 13. Bouwstappen en acceptatiecriteria

Elke stap eindigt met een werkende app die op de telefoon getest kan worden.

### Stap 1: Fundament
Skelet, PWA, opslag, programma-data, navigatie, Vandaag-scherm (statisch op basis van data).
- [ ] App opent via lokale server en via GitHub Pages; installeerbaar op Android ("App installeren").
- [ ] Werkt offline na eerste bezoek (vliegtuigmodus test).
- [ ] `program.js` bevat alle fases, workouts, loopplannen, oefeningen en gewoontes uit sectie 6.
- [ ] Data overleeft herladen en herstart van de telefoon; `storage.persist()` aangevraagd en zichtbaar.
- [ ] Vandaag toont fase, week, weekdoel en volgende training.

### Stap 2: Nulmeting en metingen
- [ ] Nulmeting invoeren; fase 1 wordt ontgrendeld; mijlpaal "Nulmeting vastgelegd".
- [ ] Gewicht en buikomtrek invoeren, bewerken en verwijderen.

### Stap 3: Trainingsmodus
- [ ] Training starten, sets loggen met steppers, vorige keer en voorstel zichtbaar.
- [ ] Rusttimer start na afvinken, klopt ook na scherm uit/aan.
- [ ] Wake Lock actief tijdens training.
- [ ] Onderbroken training hervatten.
- [ ] Progressie-advies volgens 5.5, getest met unit tests.

### Stap 4: Loopsessies loggen
- [ ] Loopschema van de juiste loopweek wordt getoond als referentie.
- [ ] Duur, afstand en tempo loggen; tempo vooraf berekend en aanpasbaar.
- [ ] `longestContinuousMin` correct afgeleid of gevraagd.
- [ ] Fase 1: loopblok en logformulier volgen direct na de kracht in dezelfde sessie.

### Stap 5: Weekdoel, reeks, fases, Plan B, gewoontes
- [ ] Weekdoel, Plan B-limiet, joker en reeks volgens 5.1 en 5.2, met unit tests (inclusief weekgrenzen en jaarwisseling, ISO-week 53).
- [ ] Fasevoortgang volgens 5.3 met felicitatiescherm.
- [ ] Gewoontes per dag invullen, stapelend per fase, weekscore.
- [ ] Actieve dag loggen.

### Stap 6: Records en mijlpalen
- [ ] Records volgens 5.6 met melding direct na de set.
- [ ] Alle mijlpalen uit sectie 7 met unit tests; beloningen invullen en tonen.

### Stap 7: Voortgang en geschiedenis
- [ ] Alle grafieken uit 8.5, correcte weekgemiddelden.
- [ ] Kalender en sessielijst met bewerken en verwijderen.

### Stap 8: Backup en AI-export
- [ ] Backup export en import, inclusief validatie en voorbeeld.
- [ ] AI-export volgens sectie 9, deelbaar via Android-deelmenu, fallback klembord.
- [ ] Backup-herinnering na 30 dagen.

### Stap 9: Afwerking
- [ ] Iconen en splash, thema's, lege toestanden, microcopy gecontroleerd (geen em dashes).
- [ ] Lighthouse PWA-check zonder fouten.
- [ ] Een volledige week doorgelopen met testdata.

---

## 14. Testen

- `logic.js` bevat alleen pure functies (datum als parameter, geen `Date.now()` binnenin) zodat ze met `node --test` te testen zijn.
- Minimaal testen: ISO-weekberekening, weekdoel incl. Plan B-limiet, reeks met joker, fasepoorten, week-in-fase, progressievoorstel per increment-type, records, elke mijlpaalvoorwaarde, weekgemiddelde gewicht.
- Testdata-generator in Instellingen (alleen zichtbaar met `?debug=1`) die 6 weken realistische data aanmaakt.

---

## 15. Publiceren via GitHub Pages

1. Maak een **publieke** repository aan (GitHub Pages op een private repository vraagt een betaald account). De repository bevat alleen code; trainingsdata staat alleen op de telefoon.
2. Push de bestanden naar `main`.
3. GitHub: Settings > Pages > Source: "Deploy from a branch", branch `main`, map `/ (root)`.
4. De app staat op `https://<gebruikersnaam>.github.io/<repo>/`. Gebruik daarom overal **relatieve paden**; in het manifest `"start_url": "./"` en `"scope": "./"`, en registreer de service worker met `./sw.js`.
5. Open de link op de telefoon in Chrome, menu > "App installeren" of "Toevoegen aan startscherm".
6. Bij elke nieuwe versie: verhoog `CACHE_VERSION` in `sw.js`. De app toont "Nieuwe versie beschikbaar, herladen?" zodra de nieuwe service worker klaarstaat.

---

## 16. Bewust niet in versie 1

| Onderwerp | Waarom niet | Mogelijk later |
| --- | --- | --- |
| Pushmeldingen | Vereisen een server voor betrouwbare werking | Agenda-afspraken gebruiken; later eventueel Web Push |
| Cloud-sync | Vereist account en server | Backup-bestand in Google Drive zetten |
| Looptimer en GPS-tracking | Het Samsung-horloge meet het hardlopen | Eventueel automatische import uit Samsung Health, als daar een bruikbare export voor is |
| Foto's | Opslagruimte en privacy | Foto's in de eigen galerij houden |
| Calorieën tellen | Bewuste keuze voor gewoontes | n.v.t. |

## 17. Na week 16

De datastructuur ondersteunt meerdere programma's: `program.js` kan later een tweede programma bevatten (bijvoorbeeld een 4-daags upper/lower-schema, een 5 km-sneller-schema of een nieuw vetverliesblok). Bij `programma_klaar` biedt de app aan een nieuw programma te kiezen; historie, records, reeks en gewoontes blijven doorlopen.
