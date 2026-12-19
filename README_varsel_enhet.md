# Varsel – Enhet (batteri + signal + uptime)

## 1. Formål

Denne automasjonen samler overvåkning av alle batteridrevne enheter og Uptime Kuma-tjenester i ett enkelt Pushover-varsel.

Du får én samlet oversikt over lavt batteri, enheter som ikke har rapportert på lang tid, enheter som nettopp mistet signal, og status på tjenester overvåket via Uptime Kuma.

## 2. Eksempler på bruk

- **Lavt batteri:** Varsel onsdag kl. 09:00: «Kjøkkenvindu-sensor: 15 %, Dørklokke: 8 %»
- **Signal mistet:** En temperatursensor på hytta har ikke rapportert på 3 dager. Varslet vises i ukentlig sjekk.
- **Raskt signal-tap:** En sensor ble stille for over 5 timer siden. Du får varsel neste 4-timers syklus, altså 5–9 timer etter siste livstegn.
- **Uptime Kuma offline:** En viktig tjeneste (f.eks. nettverkskamera) går offline → umiddelbart varsel.
- **Uptime Kuma online igjen:** Tjenesten er tilbake → varsel om at den er oppe igjen.

## 3. FAQ – Ofte stilte spørsmål

**Hva er Uptime Kuma?**
Uptime Kuma er et verktøy for å overvåke om tjenester og nettsider er tilgjengelige. Home Assistant kan vise status fra Uptime Kuma som sensorer.

**Hva er forskjellen på «langsomt signal» og «raskt signal»?**
«Langsomt signal» (Del 2) rapporterer enheter som ikke har kommunisert på mer enn 72 timer (standard). «Raskt signal» (Del 3) fanger opp enheter som nettopp passerte 5-timersterskelen – slik at du varsles raskere uten å drukne i varsler.

**Hvorfor 5 timer, og ikke raskere?**
En Shelly WiFi-sensor melder seg hver 2. time. Går ett livstegn tapt i nettet, er den stille i 4 timer selv om den virker. Home Assistant sier «utilgjengelig» først etter ca. 4,5 timer. En grense under 5 timer ville derfor gitt falske varsler.

**Hva med enheter som melder seg sjeldnere enn det?**
Noen dørkontakter melder seg bare hver 12. time når døren står i ro. Legg dem i ignorer-listen, eller sett terskelen høyere.

**Kan jeg ignorere spesifikke enheter?**
Ja, du kan legge til enheter eller devices i ignore-listene. De vil da utelates fra alle rapporter.

**Sender den varsel selv om alt er OK?**
Nei.

**Når kommer påminnelsen?**
Onsdager kl. 09:00, samme tid som for snøsmelt, tappevann og utelys. Den kommer bare når noe har stått i 72 timer eller mer. En feil som er nyere, er nettopp varslet. Når påminnelsen først sendes, viser den alt som står.

**Og lavt batteri?**
Lavt batteri har ikke noe eget varsel fra før. Det er derfor alltid med i onsdagssjekken, uansett hvor nytt det er.

**Hvor lenge er varselet synlig?**
Det første varselet er synlig til påminnelsen kan komme. Påminnelsen er synlig i en uke.

**Får jeg varsel om en enhet som virker, men der verdien aldri endrer seg?**
Nei. En enhet som svarer jevnlig regnes som sett, også når verdien er den samme hver gang (f.eks. en klokke ingen har rørt på noen timer). Enheter som står som «Utilgjengelig» eller «Ukjent» regnes ikke som sett.

**Hva skjer når Home Assistant starter på nytt?**
Da glemmer Home Assistant når enhetene sist ble sett. Velg en tekst-hjelper som «Minne for sist sett», så husker automasjonen det. Varselet viser da riktig tid. Er tiden tapt, står det «ikke sett siden HA startet».

**Får jeg en bølge av varsler etter et strømbrudd?**
Nei. Etter en omstart får alle enheter hele ventetiden på seg til å melde seg. En enhet som virker, varsles ikke.

**En enhet har vært borte lenge, og Home Assistant starter ofte på nytt. Blir den glemt?**
Nei, ikke når minnet er i bruk. Automasjonen teller hvor lenge enheten har vært borte mens Home Assistant har vært på.

**Hva er «kritisk Uptime-sensor»?**
Sensorer du velger som kritiske vil trigge umiddelbart varsel – uten å vente på planlagt kjøretid.

## 4. Hva slags info trengs

- Batteridrevne enheter i Home Assistant (oppdages automatisk)
- Valgfritt: Uptime Kuma-sensorer
- Valgfritt: kritiske Uptime-sensorer for umiddelbar varsling
- Valgfritt: ignore-lister for enheter/devices som skal ekskluderes
- Anbefalt: en tekst-hjelper til «Minne for sist sett» (se 10.1.2). Uten den kommer varselet om en død enhet ca. 4 timer senere for enheter uten `last_seen`
- Valgfritt: `sensor.home_assistant_running` for restart-deteksjon (se 10.1.1)
- Pushover-integrasjon og script `script.varsel_pushover_send_melding_webhome`, versjon **2026.08.01 eller nyere**

**Oppdaterer du et eldre anlegg?** Oppdater Pushover-scriptet først. Eldre utgaver forstår ikke levetid i timer, og varslene forsvinner da etter 6 timer i stedet for 7 dager.

## 5. Innstillinger

**Planlagt sjekk:**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Tid for planlagt sjekk | 09:00 | Klokkeslett for påminnelsen |
| Ukedag(er) | Onsdag | Ukedager påminnelsen kan sendes. Ingen valgt = ingen påminnelse |

**Filtrering (gjelder alle sjekkene):**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Ignorer entities | (tomt) | Spesifikke entiteter som utelates fra alle rapporter |
| Ignorer devices | (tomt) | Devices der alle batterisensorer utelates |

**Sist sett etter omstart:**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Minne for sist sett | (tomt) | Tekst-hjelper (`input_text`, maks lengde 255). Husker når inntil 28 enheter sist ble sett. Bruk en egen hjelper |

**Del 1 – Batterinivå:**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Terskel for lavt batteri (%) | 30 | Varsle når batterinivå er under denne verdien |

**Del 2 – Signal langsomt:**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Maks tid siden sist signal (timer) | 72 | Varsle hvis enhet ikke er sett på mer enn dette |

**Del 3 – Signal raskt:**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Nedre grense – min. tid siden sist signal (timer) | 5 | Fanger opp enheter som nettopp passerte terskelen. Kan settes fra 5 til 24 timer i steg på 1 time. Står det lavere fra før, brukes 5 |

**Del 4 – Uptime Kuma:**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Kritiske status-sensorer | (tomt) | Sensorer som trigger umiddelbart varsel |

**Varsling (Valgfri):**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Pushover destination | pushover | Mottakergruppe for vanlige varsler |
| Pushover prioritet – generell | 0 | Prioritet for vanlige varsler |
| Pushover prioritet – kritisk offline | 1 | Prioritet når kritisk Uptime-sensor går offline |
| Pushover prioritet – kritisk online | −1 | Prioritet når kritisk Uptime-sensor er online igjen |
| Levetid varsel (timer) | 0 | 0 = automatisk: synlig til neste påminnelse kan komme, og 24 timer for «online igjen». Et tall gir fast levetid |
| Legg til debug-detaljer | false | Legg til ekstra sporingsinformasjon i meldingen |

## 6. Funksjonsbeskrivelse

**Planlagt sjekk (påminnelsen):**
Sendes bare når minst én av disse er sann:

- en enhet har vært borte lenger enn `max_age` (72 timer)
- noe i Uptime Kuma har vært offline like lenge, eller var offline allerede da Home Assistant startet (tiden er da ukjent, og står som «minst …»)
- en enhet har lavt batteri

**Planlagt/manuell sjekk:**
Én samlet melding sendes med alle funn fra de fire delene:

1. **Del 1 – Batterinivå:** Leser alle sensor-entiteter med batteriprosent og binary_sensor-entiteter med «lavt batteri»-indikasjon. Enheter under terskelen listes opp.
2. **Del 2 – Signal langsomt:** Finner batteridrevne enheter som ikke har rapportert innen `max_age` (standard 72 timer). Viser også samlet liste fra terskel og opp.
3. **Del 3 – Signal raskt:** Finner enheter som nettopp passerte `last_seen_threshold` (standard 5 timer), regnet fra siste ekte livstegn. Vinduet er én 4-timers syklus bredt, slik at samme enhet varsles én gang.
4. **Del 4 – Uptime Kuma:** Samler status for Uptime Kuma-enheter og bygger statuslinjer. Status `pending` (Uptime Kuma prøver fortsatt å få kontakt) og `maintenance` regnes ikke som offline – enheten varsles først når den faktisk går til `down`. En enhet som står i `pending` kan fortsatt vises under «Ustabil oppetid» hvis oppetiden siste døgn er under 99,5 %.

**Viktig dedupliseringsregel:** Hvis en enhet er nevnt i en tidligere del av samme melding, vises den ikke på nytt i en senere del.

**4-timers syklus:**
Kjøres automatisk hver 4. time. Sender melding om nylig mistet signal og Uptime Kuma-enheter som gikk offline (`down`) siden forrige 4-timers sjekk. Enheter som bare står i `pending` utløser ikke varsel.

**Minne for sist sett:**
Oppdateres hver time (20 minutter før hel time), ved hver 4-timers sjekk og når Home Assistant slås av. Da sendes det aldri varsel. Uten hjelper kjøres ikke dette.

**Kritisk Uptime-trigger:**
Kritisk-merkede Uptime-sensorer trigger umiddelbart varsel ved statusendring (offline eller online igjen), med egen prioritet.

## 7. Resultat

Resultatet er ett eller flere Pushover-varsler. Er «Minne for sist sett» valgt, skrives den hjelperen. Ellers skrives ingenting:
- Planlagt/manuell sjekk: én samlet melding
- Kritisk Uptime-trigger: umiddelbar melding

## 8. Varsling

Varsling er aktiv som standard (pushover destination er satt til `pushover`).

**Planlagt sjekk – eksempel på melding:**
> **Lavt batteri:**
> - Kjøkkenvindu: 15 %
> - Dørklokke: 8 %
>
> Ikke sett siste 72h (| tid siden sist sett):
> - Hytte-sensor | 4d 2h
>
> Neste påminnelse: onsdag 13.1. kl. 09:00 hvis feilen står.

**Nylig mistet signal:**
> 🔴 Sensor (Bad) mistet signal
> Disse enhetene har ikke meldt seg på over 5h (| tid siden sist sett):
> - Sensor (Bad) | 6h 12m

**Etter omstart:**
> 🔴 2 enheter uten signal etter restart
> Disse enhetene har ikke meldt seg etter at HA startet på nytt 07.01. kl. 13:02 (| tid siden sist sett):
> - Dør Inngang | 2d 10h
> - Bryter (Gang) | ikke sett siden HA startet 04.01. kl. 06:00 (3d 13h)

**Kritisk Uptime offline:**
> **🔴 Offline:**
> - Nettverkskamera | 5 min / 98–100%

**Kritisk Uptime online igjen:**
> **🟢 Online igjen:**
> - Nettverkskamera

## 9. Annet

### 9.1 Prioritering av «sist sett»-data

**Siste livstegn** bestemmer både når det varsles og hvilken tid som vises. Eneste forskjell: ventetiden før varselet regnes aldri fra før Home Assistant startet, så en omstart gir ikke varsel om enheter som virker.

Siste livstegn er det første av disse som finnes:
1. `last_seen` fra enheten
2. Siste verdi som kom mer enn 10 minutter etter at Home Assistant startet, også når verdien var den samme som før (`last_reported`). Verdier fra selve oppstarten er gjenopprettet, og regnes ikke. Faste opplysninger fra Battery Notes (batteritype osv.) regnes heller ikke
3. Minnet for sist sett
4. Da enheten ble «utilgjengelig» (bare når minnet mangler)
5. «ikke sett siden HA startet», når ingenting av dette finnes

Minnet oppdateres hver time, så tiden kan være inntil 1 time for lang for enheter uten `last_seen`.

`last_seen` leses fra attributtet på entiteten, eller fra egne `last_seen`-entiteter. Finnes den, brukes bare den.

**«Utilgjengelig» er ikke et livstegn.** Før 2026.12.04 begynte ventetiden på nytt når Home Assistant ga opp en enhet. En Shelly uten `last_seen` ble da varslet ca. 4 timer for sent, og en Zigbee-enhet ble varslet to ganger. Nå telles det fra siste ekte livstegn. Det krever at «Minne for sist sett» er valgt. Uten minnet er det som før.

**Hvor ofte enhetene melder seg** (målt over 10 døgn i desember 2026):

| Enhet | Lengste stillhet når den virker |
|---|---|
| Shelly H&T (WiFi) | 2 timer, og 4 timer når ett livstegn går tapt |
| Shelly BLU H&T og andre Bluetooth-sensorer | Under 10 minutter |
| Aqara magnetkontakt (Zigbee) | Under 1 time |
| Philips Hue-bryter (Zigbee) | 2 timer |
| IKEA dørkontakt (Zigbee) | 12 timer. Bør ignoreres |

**Verdt å vite:** Noen integrasjoner fortsetter å skrive siste kjente verdi selv om enheten er borte. Slike enheter kan da se levende ut. Sammenlign listen over enheter før og etter når blueprinten tas i bruk på et nytt anlegg.

## 10. Avansert

### 10.1 Forutsettninger

- Batteridrevne enheter i Home Assistant med batteri-sensorer
- Valgfritt: Uptime Kuma-integrasjon
- Valgfritt: `sensor.home_assistant_running` (restart-deteksjon, se 10.1.1)
- Pushover-integrasjon og script `script.varsel_pushover_send_melding_webhome`, versjon **2026.08.01 eller nyere**

### 10.1.1 Restart-deteksjon (`sensor.home_assistant_running`)

**Hva den gjør:** Etter en omstart av Home Assistant får alle entiteter ny `last_changed`. Batterienheter som ikke har rapportert siden omstarten ser da ut som de «mistet signal» samtidig. Blueprinten sammenligner derfor tidspunktet enhetene mistet signal med tidspunktet Home Assistant startet. Hvis **alle** nylig-mistet-enhetene ligger innenfor 10 minutter av oppstarten, eller sist ble sett før den, blir tittelen «… uten signal etter restart» i stedet for «… mistet signal». Den første linja i varselet sier også når Home Assistant startet.

**Forutsetning:** Blueprinten leser den hardkodede entiteten `sensor.home_assistant_running`. Den finnes **ikke** i Home Assistant fra før og må opprettes én gang per installasjon. Tilstanden skal være tidspunktet Home Assistant sist startet (timestamp).

**Slik opprettes den (ingen YAML, ingen omstart):**
1. Innstillinger → Enheter og tjenester → Legg til integrasjon → søk **Uptime** (Home Assistants egen, ikke Uptime Kuma) → Send inn.
2. Integrasjonen lager entiteten `sensor.uptime` (kan hete `sensor.oppetid` e.l. avhengig av språk).
3. Åpne entiteten → tannhjul → endre **Entitets-ID** til `sensor.home_assistant_running`. Navn kan settes til «Home Assistant Running».
4. Kontroller i Utviklerverktøy → Tilstander at `sensor.home_assistant_running` viser et tidspunkt.

**Verdt å vite:**
- Rett etter at integrasjonen er lagt til viser sensoren tidspunktet den ble lagt til, ikke forrige omstart. Den blir riktig fra og med neste omstart av Home Assistant.
- Mangler sensoren, brukes tidspunktet da den eldste entiteten i Home Assistant ble opprettet. Det er rett etter oppstart, så sensoren trengs normalt ikke.
- I tracen vises verdiene i steget «Steg 1H - HA restart-tid» (`ha_start_ts`, `ha_start_age_s`) og resultatet i «Steg 11A» (`all_offline_at_restart`).

### 10.1.2 Minne for sist sett

1. Innstillinger → Enheter og tjenester → Hjelpere → Opprett → **Tekst**. Navn: `Varsel - Enhet Sist sett`. Maks lengde: **255**. Entitets-ID: `input_text.varsel_enhet_sist_sett`.
2. Velg hjelperen i automasjonen under «Sist sett etter omstart».

Innholdet er «s» og 9 tegn per enhet: 4 tegn for enheten, 4 for tidspunktet og 1 for hvor mange 4-timers sjekker på rad den har vært borte (stor bokstav = tiden er tapt). Er det flere enn 28 enheter, beholdes de som har vært borte lengst. Innholdet skal ikke endres for hånd. Inneholder hjelperen noe annet, røres den ikke.

**Enheter som var døde før minnet ble tatt i bruk,** står med «ikke sett siden HA startet». Finnes den riktige tiden i historikken, kan den legges inn én gang.

### 10.2 Eksempler

Ingen YAML-eksempler for denne automasjonen.

### 10.3 Relevante automasjoner og script

| Blueprint | Formål |
|---|---|
| [varsel_pushover.yaml](./blueprints/scripts/varsel_pushover.yaml) | Felles script for Pushover-utsending |

### 10.4 Beregnede verdier og variabler

| Variabel | Beskrivelse |
|---|---|
| `lang_offline_raw` | Rå liste over enheter med langsomt signal |
| `lang_offline_clean` | Renset og deduplisert liste |
| `nylig_mistet_raw` | Rå liste over enheter med nylig mistet signal |
| `nylig_mistet_clean` | Renset og deduplisert liste |
| `lite_batteri_prosent_clean` | Renset liste med lavt batteriprosent |
| Uptime-statuslinjer | Formaterte linjer per Uptime Kuma-sensor |
| `last_seen_threshold_hours` | Nedre grense i hele timer, minst 5. Automasjoner laget før juli 2026 har grensen lagret som varighet (`hours`/`minutes`/`seconds`) |
| `device_activity_index` | Per enhet: hvor lenge det er telt mot varselet (`varsel_age_s`), og hva det er telt fra (`varsel_fra`: `livstegn`, `minne`, `HA startet` eller `siste endring`). `winner_entity` og `winner_source` viser siste endring i Home Assistant, også overgang til «utilgjengelig». `sist_txt` er teksten som vises, `tapt` = 1 når tiden er tapt, `stille` = antall 4-timers sjekker på rad uten livstegn, `lenge` = 1 når den hører til i «langsomt signal» |
| `faults_since`, `next_reminder_ts`, `alert_ttl_hours` | Når feilene som står nå begynte, når neste påminnelse kan komme, og hvor lenge varselet er synlig |
| `reminder_due` | Om den planlagte sjekken har noe som er gammelt nok til å sendes |
| `last_seen_map`, `memory_new` | Minnet slik det ble lest, og slik det blir skrevet |

### 10.5 Feilhåndtering

| Situasjon | Håndtering |
|---|---|
| Ingen avvik funnet | Ingen varsel sendes |
| Planlagt sjekk, og alt er nyere enn 72 timer | Ingen varsel sendes. Feilene er varslet fra før |
| Home Assistant er nede onsdag kl. 09:00 | Påminnelsen den uka uteblir |
| Home Assistant ble startet rett før onsdag kl. 09:00 | Enhetene får først 5 timer på seg. De varsles da i 4-timers sjekken samme dag |
| Entitet utilgjengelig | Hoppes over, inngår ikke i rapport |
| Kritisk Uptime-sensor endrer status | Umiddelbart varsel med kritisk prioritet |

### 10.6 Varsling og debug info

- Sett «Legg til debug-detaljer i varselet» til `true` (i Varsling-seksjonen) for ekstra sporingsinformasjon i varselet
- Automasjonen lagrer de 40 siste kjøringene. Minnet oppdateres hver time, så 4-timers sjekkene kan leses i ca. ett døgn
- Separate Pushover-prioriteter for: vanlig varsel, kritisk offline, kritisk online/annen endring

## 11. Dokumentasjon

- Blueprint: https://github.com/surematu/WebHomeHelpFiles/blob/main/blueprints/automation/varsel_enhet.yaml
- Pushover script: [README_varsel_pushover.md](./README_varsel_pushover.md)
