# Kontaktor-overvåking – Installasjon på et nytt anlegg

Oppskrift for å sette opp overvåking av kontaktorer som skal ligge inne (f.eks. elkolber i varmtvannsberedere) på en ny Home Assistant-instans: én robot per kontaktor, feil-hjelpere, tavlestatus, fellesfeil, overordnet robot, Pushover og dashbord. Oppsettet er det samme som for tappevann på vtoppen.

Oppskriften er skrevet slik at den kan følges både for hånd og av en AI-assistent som jobber i nettleseren (se §11).

I eksemplene står **«Tappevann»** for anlegget og **«RS50-54»** for en tavle. Bytt med anleggets egne navn.

Versjon: 2026.12.04

## 1. Hva løsningen består av

| Del | Fil | Antall | Hva den gjør |
|---|---|---|---|
| Kontaktor - Styring og overvåking | [blueprints/automation/kontaktor_styring_overvaking.yaml](./blueprints/automation/kontaktor_styring_overvaking.yaml) | 1 robot per kontaktor | Sjekker feil tilstand, spole, ingen last, ikke full last, henger inne og vern. Skriver hva som er feil i feilteksten |
| Feiltekst-hjelper | – | 1 per kontaktor | input_text med «OK» eller hva som er feil. Leses av den overordnede roboten og vises på dashbordet |
| Feil-hjelper | – | 1 per kontaktor | input_boolean som roboten slår PÅ ved feil og AV når kontaktoren er OK |
| Status-sensorer | [packages/kontaktor_overvaking_status_eksempel.yaml](./packages/kontaktor_overvaking_status_eksempel.yaml) | 2 per tavle, 5 for anlegget | Antall feil og status per tavle (grønn / gul / rød), antall feil totalt, Fellesfeil, Fellesfeil årsak, samlet status og statustekst til hjemsiden |
| Kontaktor - Fellesfeil varsel | [blueprints/automation/kontaktor_fellesfeil.yaml](./blueprints/automation/kontaktor_fellesfeil.yaml) | 1 robot for anlegget | Sender alle varsler: ny feil straks, kontaktor i manuell, samlet påminnelse onsdager kl. 09:00 (når en feil har stått i 72 timer), «OK igjen» og «Tilbake i normal drift» |
| Andre feil (valgfri) | Samme eksempelfil som status-sensorene | Etter behov per tavle | F.eks. kaldt varmtvann eller varmepumpe som ikke leverer varme. binary_sensor med forsinkelse |
| Feil sist varslet og Varslede feil | – | 1 av hver for anlegget | input_datetime og input_text som den overordnede roboten bruker |
| Dashbord | [dashboards/kontaktor_overvaking_dashbord_eksempel.yaml](./dashboards/kontaktor_overvaking_dashbord_eksempel.yaml) | 4 typer visninger og 1 hjemsideknapp | Oversikt, side og admin-side per tavle, admin info, lang knapp på hjemsiden |
| Pushover-script | [blueprints/scripts/varsel_pushover.yaml](./blueprints/scripts/varsel_pushover.yaml) | 1 script | Sender varslene. Versjon 2026.08.01 eller nyere |

Funksjonen er beskrevet i [README_kontaktor_styring_overvaking.md](./README_kontaktor_styring_overvaking.md) og [README_kontaktor_fellesfeil.md](./README_kontaktor_fellesfeil.md).

Kjeden er:

```
bryter + spole + last → <bryternavn> - Robot → <navn> Feiltekst ──→ <Anlegg> - Robot (overordnet) → Pushover
                                              → <bryternavn> Feil (feil-hjelper, til dashbordet)
                                                        ↓
           Antall feil per tavle → Status per tavle → Antall feil totalt → Fellesfeil + Fellesfeil årsak
                                       ↑
               Andre feil per tavle (f.eks. varmtvann, varmepumpe)
                                       ↓
                          <Anlegg> - Robot (overordnet) → Pushover

Status per tavle → <Anlegg> - Status + <Anlegg> - Status tekst → hjemsideknappen (grønn / gul / rød)
```

Farger (status per tavle):

| Status | Farge | Når | Fellesfeil og Pushover |
|---|---|---|---|
| I drift | Grønn | Alt OK | Nei |
| Under sjekk | Gul | Temperaturen er lav nå, men ikke lenge nok til alarm | Nei |
| Avvik | Gul | Halvparten eller færre av kontaktorene (berederne) på tavla har feil | Ja |
| Problem | Rød | Flere enn halvparten har feil, eller en av andre feil er PÅ (alarm etter forsinkelsen) | Ja |
| Ikke overvåket | Grå | Ingen kontaktorer lagt inn | Nei |

Hvem varsler hva:

| Hvem | Sender |
|---|---|
| Robot per kontaktor | Ingenting. Den finner feilen og skriver feilteksten. Er den overordnede roboten AV, varsler den selv |
| Overordnet robot | Alt: ny feil straks (også når andre feil står), andre feil, kontaktor i manuell, samlet påminnelse onsdager kl. 09:00 (når en feil har stått i 72 timer), «OK igjen» og «Tilbake i normal drift» |

## 2. Arbeidsregler

Anleggene er i drift og eies av kunder. Går ikke varmtvannet, merker mange det.

- **Se først, endre etterpå.** Kartlegg (§3 og §4) uten å endre noe, og avklar planen med den som forvalter anlegget.
- **Én kontaktor først.** Sett opp én kontaktor, sjekk sporloggen, og få den godkjent før de andre legges inn.
- **Ikke slå kontaktorer av for å teste.** Overvåkingen skal kunne testes uten å røre utgangene (§12).
- **Kontaktorkortet skal aldri kunne slå av en kontaktor.** Bruk kortet slik det er i eksemplet (alle trykk åpner info).
- **Den gamle løsningen skal virke hele tiden.** Nye sider legges som egne visninger og skjules for andre enn admin til de er godkjent.
- **Si fra om det som ikke er testet.** Skill mellom «sett virke i Home Assistant» og «bare kontrollert i kode».

## 3. Kartlegging før start

| Hva | Hvor det brukes | Eksempel |
|---|---|---|
| Tavler og navn på dem | Status-sensorer, tavlesider | RS50-54 |
| Per kontaktor: bryter (switch) og navnet | Robot, feil-hjelper | `switch.tavle_rs52_vvb_xk1_rs52_434_002_xo01_1`, «VVB XK1 (+RS52=434.002-XO01.1)» |
| Per kontaktor: sensor for spoleeffekt | Robot | `sensor.tavle_rs52_vvb_xk1_rs52_434_002_xo01_1_kontaktor_effekt` |
| Per kontaktor: sensor for last | Robot | `sensor.tavle_rs52_rs52_434_002_xi1_vvb_xk1_effekt_kalkulert` |
| Per kontaktor: vern fra reléet (Shelly: Overcurrent, Overheating, Overvoltage, Overpowering) | Robot | `binary_sensor.<bryter-ID>_overcurrent` |
| Kontaktorer som står AV med vilje | Sluttkontroll | Disse vil gi «Feil tilstand»-feil |
| Pushover-scriptet og versjon | §5 | `script.varsel_pushover_send_melding_webhome` |
| Bubble Card installert (HACS) | Dashbord | – |
| Systembilder med temperaturer (picture-elements) | Oversikt | Fra eksisterende dashbord |
| Bruker-ID til admin | Skjule sider under testing | Innstillinger → Personer → Brukere |

Kontroller også hva lastsensoren faktisk måler. Med én strømtang per kurs i IT-nett faller målt effekt til ca. 58 % (1/√3) når ett av elementene på den målte lederen kobler ut på termostat. Det er normal drift, og noteres i admin-delen på tavlesiden.

## 4. Finn grensene

Se på historikken for spole og last for hver kontaktor, 3–7 døgn (mer i [README_kontaktor_overvaking.md](./README_kontaktor_overvaking.md) §10.7, skrevet for forgjengeren og gjelder fortsatt):

| Verdi | Slik finner du den | Eksempel (vtoppen) |
|---|---|---|
| Spole – forventet effekt | Normal spoleeffekt når kontaktoren ligger inne | 1,4–1,9 W |
| Last – full effekt | Høyeste vanlige nivå som nås **jevnlig** (minst hver tredje dag) | 6500 W (RS52), 8700 W og 7900 W (RS60) |
| Ingen last – forsinkelse | Minst 2–3 ganger lengste normale pause med 0 W | 60 min (lengste pause var 20 min) |
| Ikke full last | Behold 80 % / 72 t hvis full effekt nås minst én gang per tre døgn. Sett 0 % eller øk perioden ellers | 80 % / 72 t (lengste periode uten full effekt var 34 t) |

## 5. Forutsetninger

1. Home Assistant 2025.11.0 eller nyere.
2. Pushover-scriptet `script.varsel_pushover_send_melding_webhome` fra `varsel_pushover.yaml`, versjon **2026.08.01 eller nyere**.
3. **Bubble Card** fra HACS hvis eksempel-dashbordet brukes.

## 6. Hjelpere

| Hjelper | Type | Navn | Entitets-ID | Merknad |
|---|---|---|---|---|
| Feil per kontaktor | input_boolean | `<bryternavn> Feil` | `input_boolean.<bryter-ID uten switch.>_feil` | Ikon `mdi:bell-alert` |
| Feiltekst per kontaktor | input_text, maks 255 tegn | `<navn i varsel> Feiltekst`, f.eks. «VVB XK1 (RS52) Feiltekst» | `input_text.<bryter-ID uten switch.>_feiltekst` | Navnet uten «Feiltekst» står i varselet |
| Ute av drift per kontaktor (valgfri) | input_boolean | `<navn i varsel> Ute av drift` | `input_boolean.<bryter-ID uten switch.>_ute_av_drift` | Ikon `mdi:wrench-clock`. PÅ for en kontaktor som er defekt |
| Varslede feil | input_text, maks 255 tegn | `<Anlegg> - Varslede feil` | `input_text.<anlegg>_varslede_feil` | Fylles ut av den overordnede roboten. Skal ikke endres for hånd |
| Feil sist varslet | input_datetime (dato og tid) | `<Anlegg> - Feil sist varslet` | `input_datetime.<anlegg>_feil_sist_varslet` | Ikon `mdi:bell-ring`. Sett til 2000-01-01 00:00 når den er laget |

Opprettes hjelperne i brukergrensesnittet, lages ID-en av navnet. Endre ID-en etterpå slik at den følger tabellen, f.eks. `switch.tavle_rs52_vvb_xk1_rs52_434_002_xo01_1` → `input_boolean.tavle_rs52_vvb_xk1_rs52_434_002_xo01_1_feil`.

## 7. Robot per kontaktor

### 7.1 Importer blueprintene

- `https://github.com/surematu/WebHomeHelpFiles/blob/main/blueprints/automation/kontaktor_styring_overvaking.yaml`
- `https://github.com/surematu/WebHomeHelpFiles/blob/main/blueprints/automation/kontaktor_fellesfeil.yaml`

Kontroller versjonsnummeret i beskrivelsen etter import.

### 7.2 Lag roboten for én kontaktor

**Navn:** `<bryternavn> - Robot`. Entitets-ID: bryterens ID + `_robot` (endres under innstillingene for automasjonen etter lagring).

```yaml
alias: VVB XK1 (+RS52=434.002-XO01.1) - Robot
use_blueprint:
  path: surematu/kontaktor_styring_overvaking.yaml
  input:
    output_switch: switch.tavle_rs52_vvb_xk1_rs52_434_002_xo01_1
    notify_prefix: Tappevann
    expected_state: alltid_pa
    fault_latch: input_boolean.tavle_rs52_vvb_xk1_rs52_434_002_xo01_1_feil
    coil_sensor: sensor.tavle_rs52_vvb_xk1_rs52_434_002_xo01_1_kontaktor_effekt
    coil_expected: 1.7
    power_sensor: sensor.tavle_rs52_rs52_434_002_xi1_vvb_xk1_effekt_kalkulert
    power_full: 6500
    protection_sensors:
      - binary_sensor.tavle_rs52_vvb_xk1_rs52_434_002_xo01_1_overcurrent
      - binary_sensor.tavle_rs52_vvb_xk1_rs52_434_002_xo01_1_overheating
      - binary_sensor.tavle_rs52_vvb_xk1_rs52_434_002_xo01_1_overvoltage
      - binary_sensor.tavle_rs52_vvb_xk1_rs52_434_002_xo01_1_overpowering
    fault_text: input_text.tavle_rs52_vvb_xk1_rs52_434_002_xo01_1_feiltekst
    common_robot: automation.tappevann_robot   # den overordnede roboten (§9) varsler
    out_of_service: input_boolean.tavle_rs52_vvb_xk1_rs52_434_002_xo01_1_ute_av_drift   # valgfri
```

- `expected_state: alltid_pa` for kontaktorer som skal ligge inne hele tiden. `ingen` for kontaktorer som styres av noe annet. `folger` sammen med `desired_entity` for kontaktorer som skal følge en entitet.
- `control_output` (styr utgangen etter ønsket tilstand) står AV som standard. Da overvåker roboten bare. Slå den bare på når det er avtalt.
- Har kontaktoren ikke egen effektmåler, kan den overvåkes mot tavlas hovedmåler, se [README_kontaktor_styring_overvaking.md](./README_kontaktor_styring_overvaking.md) §5.

**Skru roboten av og på én gang etter at den er lagret.** Da kjører oppstartsjekken, og en feil som allerede står (f.eks. en kontaktor som er AV) blir registrert etter 5 minutter.

**Kontroll:** åpne sporloggen (trace). Kjøringen skal fullføre, `monitor_table` (steg 11) skal vise riktige målinger og grenser, og `feil_na` skal være false for en kontaktor som virker.

### 7.3 Resten av kontaktorene

Lag resten på samme måte, med grenser fra §4. Skru hver robot av og på én gang. Kontaktorer som står AV vil gå i feil og sende Pushover etter 5 minutter.

## 8. Status-sensorer

Bruk [packages/kontaktor_overvaking_status_eksempel.yaml](./packages/kontaktor_overvaking_status_eksempel.yaml), som pakkefil eller som mal-hjelpere i brukergrensesnittet med de samme malene (slik det er gjort på vtoppen).

| Nivå | Entitets-ID | Navn | Regel |
|---|---|---|---|
| Tavle | `sensor.<anlegg>_<tavle>_antall_feil` | `<Anlegg> - <tavle> Antall feil` | Antall kontaktorer der feil-hjelperen er PÅ eller roboten er AV. Tom liste = ukjent |
| Tavle | `sensor.<anlegg>_<tavle>_status` | `<Anlegg> - <tavle> Status` | I drift / Under sjekk / Avvik / Problem / Ikke overvåket, se fargetabellen i §1. Trenger antall kontaktorer på tavla og grensene for «lav nå» |
| Tavle (valgfri) | `binary_sensor.<anlegg>_<tavle>_<hva>_feil` | `<Anlegg> - <tavle> <Hva>`, f.eks. `Tappevann - RS50-54 Varmtvann` | Andre feil. Mal med «Forsinkelse på» (hvor lenge feilen må stå) og «Forsinkelse av». `device_class: problem`. Navnet står i varselet |
| Anlegg | `sensor.<anlegg>_antall_feil` | `<Anlegg> - Antall feil` | Summen av tavlene |
| Anlegg | `binary_sensor.<anlegg>_fellesfeil` | `<Anlegg> - Fellesfeil` | En tavle har Avvik eller Problem, eller den overordnede roboten er AV. `device_class: problem`. «Under sjekk» gir ikke fellesfeil |
| Anlegg | `sensor.<anlegg>_fellesfeil_arsak` | `<Anlegg> - Fellesfeil årsak` | F.eks. «RS60-62: feil på XK3, XK4.» eller «Ingen feil» (maks 255 tegn). Vises på dashbordet |
| Tavle | `sensor.<anlegg>_<tavle>_<feil>_feiltekst` | `<Anlegg> - <tavle> <feil> feiltekst` | Forklaring til en av «Andre feil», f.eks. «Leverer ikke varme (tur VP 19 °C, sirkulasjon 19 °C)». Samme ID som feilsensoren med «tekst» bak. Brukes i Pushover |
| Anlegg | `sensor.<anlegg>_status` | `<Anlegg> - Status` | Verste status av tavlene: Problem / Avvik / Under sjekk / I drift. Den overordnede roboten AV gir Avvik. Farge på hjemsideknappen |
| Anlegg | `sensor.<anlegg>_status_tekst` | `<Anlegg> - Status tekst` | Kort tekst til hjemsideknappen, skrevet for vaktmester, f.eks. «2 av 6 beredere med feil på RS60-62, varmepumpe RS50-54 under sjekk» eller «Alt i drift» |

- Listene over kontaktorer står i malen for Antall feil på hver tavle og i Fellesfeil årsak. Legges en kontaktor til eller fjernes, må begge oppdateres (og robot-listen i den overordnede roboten, §9).
- Andre feil står i fire lister: Status for tavla, Fellesfeil årsak (med tekst), Status tekst og «Andre feil» i den overordnede roboten (§9).
- Grensene for «Under sjekk» (lav nå) er de samme som i andre feil, men uten forsinkelse. De står i Status for tavla, i Status tekst og i statustekstene på dashbordet. Endres en grense, må alle stedene endres.
- Eksempel fra vtoppen: varmtvann er feil når temperaturen ut av berederen er under 50 °C i 30 min. Varmepumpe er feil når både tur fra varmepumpa og sirkulasjon til forvarmetank er under 35 °C i 10 t (RS50-54, der varmepumpa står om natta) eller 2 t (RS60-62). Finn grensene i historikken først, slik som i §4.
- Ikon: `mdi:bell-alert` på feil og antall, `mdi:water-boiler` (eller passende) på tavlestatus.
- Endres en mal-hjelper senere, må alle feltene sendes inn på nytt (f.eks. `device_class: problem` på Fellesfeil), ellers forsvinner de.

**Kontroll:** i normal drift viser tavlene «I drift», Antall feil 0 og Fellesfeil OK. Slå feil-hjelperen for én kontaktor PÅ i noen sekunder (under 2 minutter, ellers nullstiller roboten den og sender «OK igjen»): tavla skal gå til Avvik (gul) og Fellesfeil til PÅ, og tilbake når den slås AV.

## 9. Overordnet robot

**Navn:** `<Anlegg> - Robot`, entitets-ID `automation.<anlegg>_robot`.

```yaml
alias: Tappevann - Robot
use_blueprint:
  path: surematu/kontaktor_fellesfeil.yaml
  input:
    fault_texts:
      - input_text.tavle_rs52_vvb_xk1_rs52_434_002_xo01_1_feiltekst
      # … én per kontaktor
    fault_notified: input_datetime.tappevann_feil_sist_varslet
    fault_memory: input_text.tappevann_varslede_feil
    notify_prefix: Tappevann
    robots:
      - automation.tavle_rs52_vvb_xk1_rs52_434_002_xo01_1_robot
      # … alle robotene per kontaktor
    other_faults:                     # valgfri: andre feil (§8)
      - binary_sensor.tappevann_rs50_54_varmtvann_feil
      - binary_sensor.tappevann_rs50_54_varmepumpe_feil
```

Ta med `automation.<anlegg>_robot` i Fellesfeil og Fellesfeil årsak (se eksempelfila), så den vises som feil når den er AV.

Andre feil trenger ingen egen automasjon. Den overordnede roboten varsler dem.

**Uten at noen får varsel under innleggingen:** sett `pushover_destination: ""` først. Skru robotene per kontaktor av og på, og vent til «Varslede feil» er fylt ut. Ta så bort linjen. Feil som sto fra før, kommer i neste påminnelse.

Legg `automation.<anlegg>_robot` i «Automasjoner» (alt. 4) i **WebHome (WatchDog)**, så den skrus på igjen hvis noen skrur den av.

**Kontroll:** skru roboten av og på. Sporloggen (steg 12, `decision_text`) skal si hvor mange feil som står, og hvor mange som er nye.

## 10. Dashbord

Bruk [dashboards/kontaktor_overvaking_dashbord_eksempel.yaml](./dashboards/kontaktor_overvaking_dashbord_eksempel.yaml).

| Visning | For hvem | Innhold |
|---|---|---|
| Oversikt (`oversikt`, første visning) | Bruker | Tre statustekster: beredere, varmtvann og varmepumper (grønn / gul / rød). Én knapp per tavle (grønn / gul / rød / grå), systembilder med temperaturer, knapp til admin info (bare admin) |
| Tavleside (`<tavle>`, f.eks. `rs50-54`) | Bruker og admin | De samme tre tekstene for tavla, ett Bubble Card per kontaktor, total effekt, varmepumpe, knapp til admin for tavla (bare admin) |
| Admin for tavla (`<tavle>-admin`) | Admin | Målinger per kontaktor og 24 t graf over last. Tabell med målinger, alarmgrenser og hvorfor det er alarm for varmtvann og varmepumpe, 48 t temperaturgraf, alarmsensorene og den overordnede roboten |
| Admin info (`admin`) | Admin | Statusboks med feilinformasjon, Bubble Card for alle status-hjelperne, den overordnede roboten og «Feil sist varslet» |
| Hjemsiden | Alle | Lang Bubble Card-knapp: farge fra `<Anlegg> - Status`, tekst fra `<Anlegg> - Status tekst`, én underknapp per tavle (se nederst i eksempelfila) |

Valg som er gjort, og som bør beholdes for at anleggene skal se like ut:

| Element | Løsning | Hvorfor |
|---|---|---|
| Ord | Sidene som bruker og vaktmester ser, sier «bereder», ikke «kontaktor» (f.eks. «2 av 6 beredere med feil») | En vaktmester forstår det, og kan si hva som er feil når de ringer |
| Kontaktorkort | Bubble Card `switch`, lyser når PÅ. `tap_action`, `button_action` med `double_tap_action: none` og `hold_action: more-info` | Ser ut som snøsmelt, men et trykk kan aldri slå av kontaktoren |
| Underknapper | Last, spole, rød bjelle (bare ved feil), robot. `.bubble-sub-button-3` rød | Feil vises bare når den står |
| Feilboks under kontaktorkortet | Markdown med `ha-alert`: rød med feilteksten ved feil, gul «I manuell» når roboten er av, blå «Ute av drift». Skjult ellers (`visibility`) | Hva som er feil står ved kontaktoren det gjelder |
| Statustekster | Tre markdown-kort med `ha-alert`: success (grønn), warning (gul), error (rød) | Samme farger som z - System (nettverk) |
| Tavleknapper | Fire Bubble Card med `visibility`: grønn, gul (`or` for Avvik og Under sjekk), rød, grå. Temperaturen ut av berederne til høyre i samme kort | Status og temperatur står samlet |
| Hjemsideknapp | Bubble Card med `styles` som setter bakgrunn og ikon etter `<Anlegg> - Status`, `rows: 1.719` | Gul brukes også på hjemsiden, så det synes at noe er under sjekk |
| Graf over last | `statistics-graph` med 5-minutters snitt | En vanlig historikkgraf av lastsensorer som oppdateres hvert par sekund henter over en million punkter per visning |
| Admin | Admin info og egen admin-side per tavle, knapper bare for admin | Brukeren ser bare det som er relevant |

**Erstatte et eksisterende dashbord:** bygg de nye visningene som undersider som bare admin ser, med en admin-knapp fra den gamle oversikten. Når de er godkjent: ta en kopi av dashbordet (f.eks. som eget skjult dashbord som bare admin ser), fjern de gamle visningene, gjør oversikten til første visning og gi tavlesidene de gamle adressene, så lenker fra andre sider virker.

**Kontroll:** åpne hver visning som admin. Kontroller at ingen kort viser «Entitet ikke funnet».

## 11. Installasjon gjennom nettleseren (for AI-assistent)

Bruk de samme kallene som i [README_snosmelt_installasjon.md](./README_snosmelt_installasjon.md) §9 (hjelpere, entitets-ID, mal-hjelpere, blueprint-import, automasjoner, sporlogg, dashbord). I tillegg:

| Oppgave | Kall | Merknad |
|---|---|---|
| Endre en mal-hjelper | `config/config_entries/options/flow` med `handler: <entry_id>`, les `data_schema` (forslagsverdiene er dagens oppsett), send inn alle feltene igjen | Felt som ikke sendes, forsvinner |
| Finne alle steder en entitet brukes | Søk i alle dashbord (`lovelace/config`), alle automasjoner (`config/automation/config/<id>`) og alle mal-hjelpere (options-flyt, avbryt med `DELETE`) | Gjør dette før en entitets-ID endres |
| Kjøre oppstartsjekken | `automation.turn_off` og `automation.turn_on` på roboten | En ny robot må skrus av og på én gang |
| Teste malene uten å lagre | `render_template` med `variables` | Fanger feil i Jinja før blueprinten tas i bruk |
| Validere en blueprint | `blueprint/substitute` og deretter `validate_config` | Sjekker at triggere og handlinger er gyldige med valgte innganger |

## 12. Sluttkontroll

| Nr. | Test | Forventet |
|---|---|---|
| 1 | Sporlogg for hver robot etter av/på | Fullført, riktige målinger, ingen feil for kontaktorer som virker |
| 2 | Kontaktor som står AV med vilje | Feil-hjelper PÅ og feilteksten «Er av, men skal være på» etter 5 min, rød bjelle og rød boks, tavla gul (Avvik), Pushover fra den overordnede roboten |
| 3 | Feil-hjelper PÅ i noen sekunder | Tavla gul (Avvik), Fellesfeil PÅ og hjemsideknappen gul, tilbake når den slås AV |
| 4 | Skru av én robot i over 1 minutt (avtales med mottaker) | «🔔 <Anlegg> - I manuell», og gul boks under kontaktoren |
| 5 | Skru den på igjen | Står ingen annen feil: «✅ <Anlegg> - Tilbake i normal drift» etter 1 minutt |
| 6 | Kjør den overordnede roboten manuelt | Statusmelding på Pushover, også med andre feil som er PÅ |
| 7 | Vanlig bruker | Ser ikke admin-delene |

Testene som gir Pushover (nr. 4–6) avtales på forhånd med den som mottar varslene.

## 13. Kjente begrensninger

- Med én strømtang per kurs vises ikke et dødt element som ikke henger på den målte lederen. Spolesjekken viser at kontaktoren trekker inn, ikke at hovedkontaktene leder.
- Oppstartsjekken dekker ikke på, spole, henger inne og vern. «Ingen last» og «Ikke full last» fanges når avviket oppstår på nytt etter en omstart.
- Forsinkelsene (f.eks. 72 t for «Ikke full last», 10 t for varmepumpe) starter på nytt ved omstart av Home Assistant. En feil som allerede står, blir stående.
- Er den overordnede roboten AV, varsler robotene per kontaktor selv, men andre feil og robot av varsles ikke. Fellesfeil står, og hjemsideknappen blir gul.
- Listene over kontaktorer må holdes like i Antall feil per tavle, Fellesfeil årsak og den overordnede roboten (robot og feiltekst).
- En varmepumpe som står med vilje (f.eks. nattstopp på grunn av støy) gir «Under sjekk» (gul) så lenge den står. Det sendes ikke varsel.
- Grensene for «Under sjekk» står flere steder (§8).
