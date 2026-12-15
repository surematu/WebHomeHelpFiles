# Snøsmelt – Installasjon på et nytt anlegg

Oppskrift for å sette opp hele snøsmelt-løsningen på en ny Home Assistant-instans: værstyring, én automasjon per kontaktor, feilovervåkning, fellesfeil, Pushover-varsel og dashbord.

Oppskriften er skrevet slik at den kan følges både for hånd og av en AI-assistent som jobber i nettleseren (se §9).

Versjon: 2026.12.01

## 1. Hva løsningen består av

| Del | Fil | Antall | Hva den gjør |
|---|---|---|---|
| Hjelpere | [packages/snosmelt_hjelpere.yaml](./packages/snosmelt_hjelpere.yaml) | 1 sett | Lagrer driftsstatus, årsak, tidspunkter og manuell kjøring. Faste entitets-ID-er |
| Snøsmelt - Hent data | [blueprints/automation/snosmelt_hent_data.yaml](./blueprints/automation/snosmelt_hent_data.yaml) | 1 automasjon | Leser værvarselet, avgjør om anlegget skal gå, skriver statustekstene og sender Pushover ved fellesfeil |
| Kontaktor - Styring og overvåking | [blueprints/automation/kontaktor_styring_overvaking.yaml](./blueprints/automation/kontaktor_styring_overvaking.yaml) | 1 robot per kontaktor | Slår kontaktoren av og på etter driftsstatusen, overvåker last og spole, sender Pushover ved feil |
| Feilsensorer og fellesfeil | [packages/snosmelt_fellesfeil_eksempel.yaml](./packages/snosmelt_fellesfeil_eksempel.yaml) | 1 per kontaktor, 2 per tavle, 3 for anlegget | Lamper til dashbordet: Feil per kontaktor, Status per tavle, Fellesfeil og Samlestatus |
| Dashbord | [dashboards/snosmelt_dashbord_eksempel.yaml](./dashboards/snosmelt_dashbord_eksempel.yaml) | 3 typer visninger | Startside for bruker, feilsøking for admin, én side per tavle |
| Pushover-script | [blueprints/scripts/varsel_pushover.yaml](./blueprints/scripts/varsel_pushover.yaml) | 1 script | Sender varslene. Må være versjon 2026.08.01 eller nyere |

Funksjonen er beskrevet i [README_snosmelt_hent_data.md](./README_snosmelt_hent_data.md) og [README_kontaktor_styring_overvaking.md](./README_kontaktor_styring_overvaking.md). Roboten per kontaktor het tidligere «Snøsmelt - Styr utgang», som er utgått.

Kjeden er:

```
Værvarsel → Hent data → Snøsmelt - Driftsstatus → robot (én per kontaktor) → kontaktor
                                                        ↓
              kontaktor Feil → tavle Feil/Status → Fellesfeil → Samlestatus → dashbord og Pushover
```

## 2. Arbeidsregler

Anleggene er i drift og eies av kunder. Går ikke snøsmeltingen, merker mange det.

- **Se først, endre etterpå.** Kartlegg anlegget (§3) uten å endre noe, og avklar planen med den som forvalter anlegget før første endring.
- **Én kontaktor om gangen.** Sett opp én kontaktor, test den ferdig og få den godkjent før de andre legges inn.
- **Aldri to styringer på samme kontaktor.** Finnes det en eldre snøsmelt-automasjon, skal kontaktoren fjernes fra den i samme arbeidsøkt som den nye automasjonen slås på (§6.3).
- **Den gamle løsningen skal virke hele tiden.** Blueprintene bruker egne hjelpere (`snosmelt_*`) og rører ikke eksisterende entiteter. Kontroller likevel at ingen av ID-ene i §5 finnes fra før.
- **Skjul nye sider til de er godkjent.** Sett `visible` til admin-brukeren på nye visninger.
- **Si fra om det som ikke er testet.** Skill mellom «sett virke i Home Assistant» og «bare kontrollert i kode».

## 3. Kartlegging før start

Samle dette før noe opprettes:

| Hva | Hvor det brukes | Eksempel |
|---|---|---|
| Weather-entitet med timevarsel (temperatur, nedbør, luftfuktighet) | Hent data | `weather.forecast_home` |
| Tavler og navn på dem | Tavle-sensorer, tavlesider | Tavle A |
| Per kontaktor: bryter (switch) | Robot, Feil-sensor | `switch.tavle_a_kontaktor_1` |
| Per kontaktor: sensor for last, og normal last når den er inne | Robot, Feil-sensor | `sensor.tavle_a_kontaktor_1_effekt`, 6500 W |
| Per kontaktor: sensor for spoleeffekt og normal verdi (valgfri) | Robot |
| Uten egen måler: tavlas hovedmåler, og hva kontaktoren trekker | Robot | `sensor.strommaler_inntak_effekt`, 2000 W | `sensor.tavle_a_kontaktor_1_spole_effekt`, 2,5 W |
| Eksisterende snøsmelt-automasjoner og hvilke brytere de styrer | §6.3 | – |
| Om Pushover-scriptet finnes, og hvilken versjon | §4 | `script.varsel_pushover_send_melding_webhome` |
| Installerte egendefinerte kort | Dashbord | Bubble Card, plotly-graph |
| Bruker-ID til admin | Skjule sider under testing | Innstillinger → Personer → Brukere |

**Normal last** leses av i historikken til effektsensoren mens kontaktoren er inne. Finnes det ikke historikk, måles den ved å kjøre kontaktoren en kort stund.

Kontroller også hva effektsensoren faktisk måler. Måler én strømtang flere kontaktorer, eller må effekten beregnes fordi spenningsreferansen ikke stemmer, skal dette noteres på tavlesiden (admin-seksjonen).

## 4. Forutsetninger

1. Home Assistant 2025.11.0 eller nyere.
2. Pushover-scriptet `script.varsel_pushover_send_melding_webhome` fra `varsel_pushover.yaml`, versjon **2026.08.01 eller nyere**. Eldre versjoner forstår ikke levetid i timer, og varslene får da feil levetid.
3. Egendefinerte kort fra HACS hvis eksempel-dashbordet brukes uendret: **Bubble Card** (feilsøking og tavlesider) og **plotly-graph** (historikk, kan sløyfes). Startsiden bruker bare standardkort.

## 5. Hjelpere

Opprett hjelperne i [packages/snosmelt_hjelpere.yaml](./packages/snosmelt_hjelpere.yaml), enten ved å legge pakkefila i `/config/packages/` og starte på nytt, eller som hjelpere i brukergrensesnittet.

Entitets-ID-ene er hardkodet i «Hent data» og **må være nøyaktig slik**:

| Navn | Entitets-ID | Merknad |
|---|---|---|
| Snøsmelt - Driftsstatus | `input_boolean.snosmelt_behov` | |
| Snøsmelt - Snø detektert | `input_boolean.snosmelt_sno_detektert` | |
| Snøsmelt - Rim detektert | `input_boolean.snosmelt_rim_detektert` | |
| Snøsmelt - Årsak | `input_text.snosmelt_arsak` | Maks lengde 255 |
| Snøsmelt - Årsak - Utvidet forklaring | `input_text.snosmelt_forklaring` | Maks lengde 255 |
| Snøsmelt - Værdata | `input_text.snosmelt_detaljer` | Maks lengde 255 |
| Snøsmelt - Snø sist aktiv | `input_datetime.snosmelt_sno_sist_aktiv` | Dato og tid |
| Snøsmelt - Rim sist aktivert | `input_datetime.snosmelt_rim_sist_aktivert` | Dato og tid |
| Snøsmelt - Manuellkjøring til | `input_datetime.snosmelt_manuell_til` | Dato og tid |
| Snøsmelt - Sist fullført | `input_datetime.snosmelt_sist_fullfort` | Dato og tid. Trengs for varsel hvis automasjonen stopper |
| Snøsmelt - Feil sist varslet | `input_datetime.snosmelt_feil_sist_varslet` | Dato og tid. Trengs for feilvarsel |
| Snøsmelt - Manuellkjøring | `input_button.snosmelt_manuell_kjoring` | |
| Snøsmelt - Temperatur nå | `input_number.snosmelt_temp_na` | Valgfri, til graf. −60 til 60, steg 0,1, °C |
| Snøsmelt - Rimgrense | `input_number.snosmelt_rimgrense` | Valgfri, til graf. −60 til 60, steg 0,1, °C |
| Snøsmelt - Temperatur kommende timer (min) | `input_number.snosmelt_temp_min` | Valgfri, til graf. −60 til 60, steg 0,1, °C |
| Snøsmelt - Temperatur kommende timer (maks) | `input_number.snosmelt_temp_maks` | Valgfri, til graf. −60 til 60, steg 0,1, °C |
| Snøsmelt - Nedbør kommende timer (sum) | `input_number.snosmelt_nedbor_sum` | Valgfri, til graf. 0 til 500, steg 0,1, mm |

Opprettes hjelperne i brukergrensesnittet, lages ID-en av navnet og blir feil (f.eks. `input_boolean.snosmelt_driftsstatus`). Endre ID-en etterpå slik at den er lik tabellen.

**Startverdier for nye hjelpere.** Lages hjelperne i brukergrensesnittet, får de verdier som må rettes før automasjonen slås på:

| Hjelper | Sett til | Hvorfor |
|---|---|---|
| Snøsmelt - Feil sist varslet | `2000-01-01 00:00:00` | Ny hjelper får dagens dato, og da sendes «Tilbake i normal drift» ved første kjøring |
| Snøsmelt - Snø sist aktiv og Rim sist aktivert | Verdiene fra den gamle løsningen, eller en dato langt tilbake | Ny hjelper får dagens dato kl. 00:00, og kan gi etterdrift første morgen |
| Snøsmelt - Manuellkjøring til | Et tidspunkt som er passert | |
| De fem tall-hjelperne | Startverdi 0 (`initial: 0` ved oppretting) | Ellers starter de på minimum (−60), som blir stående som et punkt i grafen |

**Kontroll:** alle 12 finnes med riktig ID (17 med tall-hjelperne), og de tre tekst-hjelperne har maks lengde 255.

## 6. Automasjoner

### 6.1 Importer blueprintene

Importer begge fra GitHub (Innstillinger → Automasjoner og scener → Blueprints → Importer blueprint):

- `https://github.com/surematu/WebHomeHelpFiles/blob/main/blueprints/automation/snosmelt_hent_data.yaml`
- `https://github.com/surematu/WebHomeHelpFiles/blob/main/blueprints/automation/kontaktor_styring_overvaking.yaml`

Kontroller versjonsnummeret i beskrivelsen etter import. GitHub kan levere en gammel utgave i noen minutter etter en endring.

### 6.2 Snøsmelt - Hent data

Lag én automasjon. Eneste påkrevde valg er weather-entiteten.

```yaml
alias: Snøsmelt - Hent data
use_blueprint:
  path: surematu/snosmelt_hent_data.yaml
  input:
    weather_entity: weather.forecast_home
```

Standardverdiene er de som er testet. Endres antall timer for manuell kjøring, må teksten på dashbordet rettes tilsvarende.

**Erstatter den en eldre automasjon,** videreføres innstillingene derfra. Eksempel fra et anlegg med 5 og 10 timer, og 28 timers manuell kjøring:

```yaml
    hours_check_warm: 5
    hours_check_cold: 10
    hours_afterrun_warm: 6      # gammel løsning: 5 timer + 1
    hours_afterrun_cold: 11     # gammel løsning: 10 timer + 1
    manual_hours: 28
```

De eldre automasjonene la én time til etterdriften i selve regnestykket. I blueprintet er tallet hele etterdriften, så det må økes med én for å gi samme oppførsel.

Har den gamle automasjonen samme navn, gi den et nytt navn og ny entitets-ID først (f.eks. `automation.snosmelt_hent_data_v1`), slik at den nye får `automation.snosmelt_hent_data`.

**Kontroll:** kjør automasjonen én gang og åpne sporingen (trace). Den skal fullføre, «Snøsmelt - Årsak» og «Snøsmelt - Årsak - Utvidet forklaring» skal ha fått tekst, og «Snøsmelt - Sist fullført» skal vise tidspunktet. Stemmer statusen med værvarselet?

### 6.3 Robot per kontaktor (Kontaktor - Styring og overvåking)

Start med **én** kontaktor.

**Navn:** automasjonen heter det samme som bryteren + « - Robot», f.eks. «Snø Q1-2 (+RS52=433.002-XO01.1) - Robot». Endre entitets-ID-en til bryterens ID + `_robot` (f.eks. `switch.tavle_rs52_sno_q1_2_rs52_433_002_xo01_1` → `automation.tavle_rs52_sno_q1_2_rs52_433_002_xo01_1_robot`) under innstillingene for automasjonen etter at den er lagret. Feilsensoren og fellesfeil-årsaken skal peke på denne ID-en.

```yaml
alias: Tavle A Kontaktor 1 - Robot
use_blueprint:
  path: surematu/kontaktor_styring_overvaking.yaml
  input:
    output_switch: switch.tavle_a_kontaktor_1
    output_name: Tavle A Kontaktor 1
    notify_prefix: Snøsmelt
    expected_state: folger                    # følger en entitet
    desired_entity: input_boolean.snosmelt_behov
    control_output: true                      # roboten kobler kontaktoren
    switch_delay_random_s: 30                 # sprer innkoblingen
    power_sensor: sensor.tavle_a_kontaktor_1_effekt
    power_full: 6500
    no_load_pct: 70                           # fast varmekabel: lav last er feil
    no_load_delay_min: 2
    not_full_pct: 0                           # «ikke full last» brukes ikke på snøsmelt
    coil_sensor: sensor.tavle_a_kontaktor_1_spole_effekt
    coil_expected: 2.5
```

Standardverdiene i blueprinten passer for en varmtvannsbereder. Verdiene over er de som skal skrives inn for snøsmelt.

Rekkefølge når det finnes en eldre styring:

1. Lag den nye automasjonen, men la den være **av**.
2. Fjern kontaktoren fra den gamle automasjonen, og kontroller at den gamle fortsatt styrer de andre.
3. Slå på den nye automasjonen. Kontaktoren skal følge driftsstatusen i løpet av noen sekunder.

Mellom steg 2 og 3 er kontaktoren uten styring. Gjør stegene rett etter hverandre.

**Anlegg med én utgang, der hele den gamle løsningen skal bort:** kontroller at anlegget står i ro (driftsstatus AV i gammel og ny løsning, bryteren av), slå av de gamle automasjonene, og opprett så den nye roboten. De gamle automasjonene slettes først når den nye er testet.

**Uten effektmåler:** utelat `power_sensor` og `power_expected`. Er effekten bare kalkulert ut fra om bryteren er på, skal den ikke brukes til overvåkning, for den kan aldri vise feil. Bruk spoleeffekten alene:

```yaml
    output_switch: switch.snosmelt_io_ute
    output_name: Oppkjørsel
    notify_prefix: Snøsmelt
    expected_state: folger
    desired_entity: input_boolean.snosmelt_behov
    control_output: true
    coil_sensor: sensor.snosmelt_io_ute_effekt_rele
    coil_expected: 2.3
```

**Uten egen effektmåler, men med en hovedmåler for tavla:** legg til hovedmåleren, hva kontaktoren trekker, og en tall-hjelper for sprangkontrollen. Roboten ser da om måleren gjør et sprang ved inn- og utkobling, og om den ligger over kontaktorens egen last mens kontaktoren står på. Se [README_kontaktor_styring_overvaking.md](./README_kontaktor_styring_overvaking.md) §2.3 og §6.

```yaml
    switch_delay_s: 150
    not_on_delay_min: 6
    main_meter_sensor: sensor.strommaler_inntak_effekt
    main_meter_expected: 2000
    main_step_counter: input_number.snosmelt_io_ute_uten_sprang
    fault_latch: input_boolean.snosmelt_io_ute_lastfeil
```

Lag de to hjelperne først: en tall-hjelper (0–100, steg 1) og en bryter-hjelper. Med sprangkontroll kobler utgangen ca. 3 minutter etter at driftsstatusen endret seg. Velg hovedmåleren for den tavla kontaktoren står i.

**Kontroll:** med driftsstatus AV skal kontaktoren være av. Start manuell kjøring: kontaktoren skal gå inn innen den tilfeldige ventetiden (0 til 30 s) og lasten skal komme opp på normalt nivå. Stopp manuell kjøring: kontaktoren skal gå ut.

## 7. Feilsensorer, fellesfeil og samlestatus

Bruk [packages/snosmelt_fellesfeil_eksempel.yaml](./packages/snosmelt_fellesfeil_eksempel.yaml) som mal, enten som pakkefil eller som mal- og gruppe-hjelpere i brukergrensesnittet med de samme malene.

| Nivå | Entitet (eksempel) | Navn | Regel |
|---|---|---|---|
| Kontaktor | `binary_sensor.<bryter-ID>_feil` (i eksempelfila: `binary_sensor.snosmelt_tavle_a_kontaktor_1_feil`) | `<bryternavn> Feil` | Problem etter 1 minutt når bryteren er på og lasten er under grensen, når driftsstatus er PÅ og bryteren er av, eller når automatikken for kontaktoren er av |
| Tavle | `binary_sensor.snosmelt_<tavle>_feil` | Snøsmelt - `<tavle>` Feil | Problem når én av kontaktorene har feil |
| Tavle | `sensor.snosmelt_<tavle>_status` | Snøsmelt - `<tavle>` Status | Av / På / Problem |
| Anlegg | `binary_sensor.snosmelt_fellesfeil` | Snøsmelt - Fellesfeil | «Hent data» er av, har ikke fullført på over 3 timer, eller en tavle har feil |
| Anlegg | `sensor.snosmelt_fellesfeil_arsak` | Snøsmelt - Fellesfeil årsak | Årsaken i klartekst, eller «Ingen feil» |
| Anlegg | `sensor.snosmelt_samlestatus` | Snøsmelt - Samlestatus | Av / På / Fellesfeil |

- **Grensen for lav last** settes til ca. 70 % av normal last, samme andel som «Ingen last – grense» i roboten.
- **Uten effektmåler** brukes spoleeffekten i feilsensoren i stedet for lasten: feil når bryteren er på og spolen trekker under ca. 30 % av normalt.
- **Med hovedmåler og sprangkontroll** legges feil-hjelperen fra roboten inn i feilsensoren (`or is_state('input_boolean.<...>_lastfeil', 'on')`). Regelen «driftsstatus PÅ og bryteren av» må da vente lenger enn robotens ventetid før kobling, f.eks. ved å kreve at driftsstatusen har vært PÅ i minst 6 minutter: `(now() - states.input_boolean.snosmelt_behov.last_changed).total_seconds() > 360`. Ellers gir hver start fellesfeil og varsel.
- **Opprett robotene før feilsensorene.** Feilsensoren slår ut når roboten ikke finnes eller er av, og gir da fellesfeil og varsel etter ett minutt.
- **Ett anlegg, én utgang:** behold de samme nivåene (utgang → «tavle» → fellesfeil), med ett navn for stedet, f.eks. «Snøsmelt - Oppkjørsel Feil» og «Snøsmelt - Oppkjørsel Status». Da er dashbord og sensorer like på alle anlegg.
- **Navn:** feilsensoren til en kontaktor følger navnet til bryteren med « Feil» bak. Alt annet har prefikset «Snøsmelt - ».
- **Ikon:** `mdi:bell-alert` på alle feilsensorer, `device_class: problem`.
- **Faste ID-er:** `binary_sensor.snosmelt_fellesfeil` og `sensor.snosmelt_fellesfeil_arsak` leses av «Hent data» og må hete nøyaktig dette. Uten dem sendes ikke Pushover ved fellesfeil.
- **Reglene «driftsstatus PÅ og bryteren av» og «automatikken er av»** skal bare ligge på kontaktorer som styres av roboten. Ellers gir kontaktorer som ennå styres av en eldre løsning falsk feil.
- **Automatikk av gir feil.** En kontaktor skal ikke stå i manuell. Slås automatikken av, blir bjella rød etter 1 minutt, fellesfeilen slår inn med årsak «Automatikken for … er av.», og det sendes Pushover hver 24. time til den er slått på igjen.

**Kontroll:** alle sensorene viser OK / Av / «Ingen feil» i normal drift. Slå av automasjonen for én kontaktor: kontaktorens Feil skal gå til Problem etter 1 minutt, deretter tavla, Fellesfeil og Samlestatus.

## 8. Dashbord

Bruk [dashboards/snosmelt_dashbord_eksempel.yaml](./dashboards/snosmelt_dashbord_eksempel.yaml). Fila inneholder tre visninger som limes inn i rå konfigurasjonsredigering og tilpasses der det står «TILPASS».

| Visning | For hvem | Innhold |
|---|---|---|
| Startside (`snosmelt`) | Bruker | Statusboks, Snø og Rim, knapp for manuell kjøring med statusboks, én flis per tavle, knapp til feilsøking (bare admin) |
| Feilsøking (`feilsoking`) | Admin | Alle statusene i hver sin boks, automatikk, historikk, værdata og tidspunkter |
| Tavleside (`tavle-a`) | Bruker og admin | Én boks per kontaktor med effekt, spoleeffekt (når bryteren er PÅ), rød bjelle ved feil og robot («<bryternavn> - Robot»). Egen admin-seksjon med målinger og merknader |

Valg som er gjort, og som bør beholdes for at anleggene skal se like ut:

| Element | Løsning | Hvorfor |
|---|---|---|
| Statusboks på startsiden | Markdown-kort med `ha-alert`: `info` (grå) «Snøsmeltingen er AV», `success` (grønn) «Snøsmelting pågår», `error` (rød) «Fellesfeil» | Skal se ut som en status, ikke som statisk tekst. Bubble Card ble prøvd og forkastet her |
| Tekst i statusboksen | «Snøsmelt - Årsak» først, «Snøsmelt - Årsak - Utvidet forklaring» med liten skrift under | Hovedstatus er kort og endres sjelden, forklaringen gir tilleggsinformasjon |
| Tavle-fliser | Tre like `tile`-kort med `visibility`, grå / gul / rød | Standardkort kan ikke bytte farge etter tekst-tilstand |
| Feil på kontaktor | Underknapp med rød bjelle som bare vises ved feil | Ingen støy i normal drift |
| Manuell kjøring | Standard `button`-kort: trykk starter og stopper, hold inne åpner «Snøsmelt - Manuellkjøring til» for å velge sluttid selv | Samme knapp dekker både fast varighet og egen sluttid |
| Spole per kontaktor | Underknapp med spoleeffekt, vises når bryteren er PÅ | Viser at kontaktoren trekker inn. Feilknappen er da nr. 3 (`.bubble-sub-button-3`) |
| Robot per kontaktor | Underknapp med robot som åpner «<bryternavn> - Robot» | Viser om automatikken er på. Slås den av, gir det feil og varsel |
| Merknader for admin | Egen seksjon som bare admin ser, med overskrift som slutter på «(Admin)» | Brukeren ser bare det som er relevant |

Begrensninger i Home Assistant som styrer utformingen:

- Markdown-kortet fjerner `style` og `slot`. Ikonet i en `ha-alert` følger typen og kan ikke byttes, og det finnes ingen grå `ha-alert` utover `info`.
- Mal-hjelpere laget i brukergrensesnittet kan ha forsinkelse (`delay_on`), men ikke egne attributter.
- I YAML må `rows` og `columns` i `grid_options` være tall, ikke tekst.

Feilsøkingssiden har også en samlet graf for rim og snø. Den leser de fem tall-hjelperne og trenger ingen egne sensorer.

**Erstatter dashbordet et eldre snøsmelt-dashbord,** lagres det gamle først som et eget skjult dashbord (f.eks. «Snøsmelting v1 (kopi)», bare for admin, ikke i sidemenyen). Knapper på andre sider som viser til gamle entiteter, pekes om til «Snøsmelt - Driftsstatus» og fellesfeilen (se knappen nederst i eksempel-dashbordet).

**Kontroll:** åpne hver visning som admin og som vanlig bruker. Kontroller grå tilstand (av), grønn (manuell kjøring) og rød (slå av én kontaktor-automasjon).

## 9. Installasjon gjennom nettleseren (for AI-assistent)

Uten MCP eller filtilgang gjøres alt i brukergrensesnittet. I en innlogget Home Assistant-fane kan de samme kallene som grensesnittet bruker kjøres fra siden:

```js
const hass = document.querySelector('home-assistant').hass;
```

| Oppgave | Kall | Merknad |
|---|---|---|
| Lese entiteter | `hass.states['<entity_id>']` | Brukes til kartlegging og kontroll |
| Opprette hjelper | `hass.callWS({type: 'input_boolean/create', name, icon})`, tilsvarende `input_text` (`max: 255`), `input_datetime` (`has_date: true, has_time: true`) og `input_button` | ID-en lages av navnet og må endres etterpå |
| Endre entitets-ID | `hass.callWS({type: 'config/entity_registry/update', entity_id, new_entity_id})` | |
| Mal- og gruppe-hjelpere | Konfigurasjonsflyt: `hass.callApi('POST', 'config/config_entries/flow', {handler: 'template'})`, deretter stegene flyten ber om | Les feltene i svaret på hvert steg før neste sendes |
| Importere blueprint | `blueprint/import` med `url`, deretter `blueprint/save` med `domain`, `path`, `yaml`, `source_url` og `allow_override: true` | Er GitHub-hurtiglageret gammelt: importer fra `.../blob/<commit-SHA>/...`, men lagre `source_url` mot `main` |
| Lage eller endre automasjon | `hass.callApi('POST', 'config/automation/config/<id>', {alias, use_blueprint: {path, input}})` | Les eksisterende konfigurasjon med `GET` først ved endring |
| Lese sporing | `trace/list` og `trace/get` med `domain: 'automation'`, `item_id` | Kontroller alltid at kjøringen fullførte |
| Dashbord | `lovelace/config` og `lovelace/config/save` med `url_path` | Lagring erstatter **hele** dashbordet. Les først, endre bare de aktuelle visningene, og ta vare på en kopi |

Arbeidsmåte:

1. Kartlegg (§3) og legg frem en plan. Ikke endre noe før planen er godkjent.
2. Følg §4 til §8 i rekkefølge, med kontrollen etter hvert steg.
3. Les tilbake det som ble lagret etter hver endring, og kontroller at alt annet er urørt.
4. Skal en automasjon prøvekjøres uten at det sendes Pushover: lagre den midlertidig med `varsel_ved_manuell_kjoring: false`, kjør den, les sporingen, og lagre den tilbake uten overstyringen.
5. Endringer som gjøres på ett anlegg og som gjelder alle, skal også inn i blueprint, pakkefiler, eksempel-dashbord og README her, med nytt versjonsnummer.

## 10. Sluttkontroll

| Nr. | Test | Forventet |
|---|---|---|
| 1 | Kjør «Hent data» manuelt | Fullfører, årsak og forklaring oppdatert, «Sist fullført» satt |
| 2 | Manuell kjøring på | Driftsstatus PÅ, kontaktoren inne innen 30 s, grønn statusboks, tavle-flis gul |
| 3 | Manuell kjøring av | Driftsstatus følger været igjen, kontaktoren ute |
| 4 | Slå en kontaktor på for hånd mens driftsstatus er AV | Roboten slår den av igjen etter ca. 2 minutter (ventetid + 95 s) |
| 5 | Slå av kontaktorens automasjon | Rød bjelle på kontaktoren etter 1 minutt, tavla Problem, Fellesfeil, rødt Pushover-varsel «🔔 Snøsmelt - Fellesfeil» ca. 1 minutt etter det |
| 6 | Slå automasjonen på igjen | Kontaktoren følger driftsstatusen straks, feilene forsvinner, og etter 1 minutt kommer Pushover «✅ Snøsmelt - Tilbake i normal drift» |
| 7 | Slå av «Hent data» | Fellesfeil med årsak «Snøsmeltingen er skrudd av». Det sendes ikke Pushover i dette tilfellet |
| 8 | Vanlig bruker | Ser startside og tavlesider, ikke admin-seksjoner og feilsøking |
| 9 | Første reelle snøfall eller rim | Start, etterdrift og stopp stemmer med statustekstene |

Testene som gir Pushover (nr. 5 og 6) avtales på forhånd med den som mottar varslene.

## 11. Etter godkjenning

- Legg inn resten av kontaktorene, én tavle om gangen, med samme rekkefølge som i §6.3.
- Fjern den gamle automasjonen når den ikke styrer noe lenger.
- Fjern `visible` fra visningene og legg knappen til snøsmelt-siden på hovedstartsiden (nederst i eksempel-dashbordet).
- Rett opp tekster som viser til gammel og ny løsning.

## 12. Kjente begrensninger

- Er «Hent data» slått av, sendes ingen Pushover. Fellesfeil-lampa blir rød.
- Når «Hent data» lagres eller blueprintet oppdateres, er automasjonen utilgjengelig et øyeblikk. Fellesfeilen blinker da på og av i samme sekund. Det gir ingen varsler, men én ekstra kjøring ett minutt senere.
- Roboten har ingen egen sjekk for at den selv har stoppet. Går ikke kontaktoren inn ved behov, fanges det av feilsensoren og fellesfeilen.
- Spådommen om neste start brukes bare i teksten. Start og stopp følger timene i innstillingene.
