# Kontaktor – Styring og overvåking (én kontaktor)

> Erstatter «Kontaktor - Overvåking» og «Snøsmelt - Styr utgang» fra 15.12.2026. De to gamle er merket utgått.

## 1. Formål

Felles blueprint for én kontaktor, enten den bare skal overvåkes (varmtvannsbereder, utelys) eller også styres (snøsmelting). Du velger ønsket tilstand: alltid PÅ, følger en entitet, eller ingen fast tilstand. Automasjonen finner feil når kontaktoren ikke står som ønsket, når spolen ikke trekker, når lasten mangler eller ikke når full effekt, når kontaktoren henger inne, eller når reléet melder vern. Har kontaktoren ikke egen effektmåler, kan den overvåkes mot tavlas hovedmåler. Det lages én automasjon per kontaktor.

Hører kontaktoren til en fellesrobot («Kontaktor - Fellesfeil varsel»), skriver automasjonen feilen i en feiltekst-hjelper, og fellesroboten sender varselet. Uten fellesrobot varsler den selv.

## 2. Eksempler på bruk

### 2.1 Varmtvannsbereder

Ønsket tilstand «Alltid PÅ», styring av. Kontaktoren skal ligge inne hele tiden. Slår noen den av, eller trekker ikke spolen, får du varsel etter noen minutter. Har elementet ikke nådd full effekt på 72 timer, får du et roligere varsel om at ett element kan være defekt.

### 2.2 Snøsmelting med egen måler per kurs

Ønsket tilstand «Følger en entitet» med «Snøsmelt behov», styring på. Kontaktoren legger inn når behovet slår inn, og ut når det er over. Trekker ikke kabelen strøm i 2 minutter, får du varsel.

### 2.3 Snøsmelting uten egen måler

Som 2.2, men med tavlas hovedmåler. Automasjonen venter 150 sekunder, leser hovedmåleren, kobler, og leser igjen. Øker ikke måleren to ganger på rad, får du varsel.

### 2.4 Utelys på tidsstyring

Ønsket tilstand «Ingen fast tilstand», styring av. Noe annet slår lyset av og på. Automasjonen sjekker bare at lyset trekker strøm når det er på, og ikke når det er av.

## 3. FAQ – Ofte stilte spørsmål

**Styrer den kontaktoren?**
Bare hvis «Styr utgangen etter ønsket tilstand» er slått på. Standard er at den bare overvåker.

**Ønsket tilstand er «Alltid PÅ», og roboten er på. Hvorfor slås ikke kontaktoren på?**
«Ønsket tilstand» sier bare hva som er riktig. Er «Styr utgangen etter ønsket tilstand» av, melder roboten feil, men rører ikke kontaktoren. Slå på «Styr utgangen», så slås den på når roboten skrus på, ved sjekken hvert 15. minutt, og når den har stått av i 5 minutter. Skal den stå av, må roboten skrus av først.

**Kobler den kontaktoren ut og inn for å teste den?**
Nei. Den måler bare ved koblinger som skjer uansett.

**Hva med pulsing?**
Automasjonen pulser ikke selv. Skal lasten pulses, gjør en annen automasjon det ved å skru «ønsket tilstand»-entiteten av og på. Sjekkene gjelder bare når kontaktoren har stått stille lenge nok, så korte pulser gir ikke feil. Er pulsene kortere enn forsinkelsene, blir heller ingen feil oppdaget i pulsene. Da er det spolen og sprangkontrollen som fanger feil.

**Hvorfor får jeg ikke varsel med en gang?**
Hver sjekk må vare sammenhengende i sin forsinkelse. Målet er at det bare varsles når det er opplagt at noe er feil.

**Hva er forskjellen på egen måler og hovedmåler?**
En egen måler måler bare denne kontaktoren, og lasten kan leses direkte. En hovedmåler måler hele tavla. Da kan automasjonen bare se om måleren ligger over kontaktorens egen last, og om den gjør et sprang når kontaktoren kobles.

**Hva betyr «uklar» sprangmåling?**
Måleren endret seg, men for lite eller for urolig til å si sikkert om det var kontaktoren. Det gir verken feil eller godkjenning.

**Hvem sender varselet?**
Fellesroboten, når den er valgt og på. Er den slått av eller ikke valgt, varsler denne automasjonen selv.

**Hvorfor står «mangler last» selv om kontaktoren er slått av?**
Lasten kan bare måles når kontaktoren er på. Feilen står til kontaktoren har vært på og lasten er i orden. Det gjelder også spolen. (Bare når feiltekst-hjelperen er valgt.)

**En kurs er defekt. Hvordan får jeg den ut av varslene?**
Slå på «Ute av drift» for kursen (en bryter-hjelper). Da slås kontaktoren ikke på, og den slås av igjen hvis noen slår den på. Det varsles ikke, og kursen er ikke med i påminnelsen. La roboten stå på. Dette er ingen elektrisk sikring: skal noen arbeide på kursen, må den kobles fra på stedet.

**Hva betyr «Måling mangler»?**
En sensor som roboten bruker (spole, last eller hovedmåler), har vært borte i 2 timer. Kontaktoren styres som før, men roboten ser ikke om noe er galt. Varselet sendes med vanlig prioritet.

**Kan jeg slå kontaktoren av eller på for hånd?**
Med styring på rettes den tilbake. Skru av automasjonen for kontaktoren først.

## 4. Hva slags info trengs

- Bryteren som styrer kontaktoren.
- Ønsket tilstand, og entiteten den skal følge hvis det er valgt.
- Valgfritt: sensor for spoleeffekt og normal verdi.
- Valgfritt: sensor for egen last og full effekt.
- Valgfritt, uten egen måler: tavlas hovedmåler, kontaktorens last, og en tall-hjelper som teller koblinger uten sprang.
- Valgfritt: en bryter-hjelper som husker feil.
- Med fellesrobot: en tekst-hjelper for feilteksten, og fellesroboten.
- Scriptet `script.varsel_pushover_send_melding_webhome`.

## 5. Innstillinger

Forslag til verdier per bruk. Tom rute = bruk standard.

| Innstilling | Standard | Varmtvannsbereder | Snøsmelt, egen måler | Snøsmelt, hovedmåler | Utelys |
|---|---:|---|---|---|---|
| Ønsket tilstand | Alltid PÅ | Alltid PÅ | Følger en entitet | Følger en entitet | Ingen fast tilstand |
| Ønsket tilstand – entitet | tom | – | Snøsmelt behov | Snøsmelt behov | – |
| Styr utgangen etter ønsket tilstand | av | av (bare overvåke) eller på (slås på igjen av seg selv) | på | på | av |
| Ventetid før innkobling | 0 s | – | 0 | 150 | – |
| Tilfeldig tillegg – maks | 0 s | – | 30 | 0 | – |
| Spole – laveste godkjente andel | 30 % | | | | |
| Spole – forsinkelse før feil | 2 min | | | | |

> Spoleforsinkelsen gjelder også påminnelsen på faste ukedager. Lav spoleeffekt tas bare med når den har ligget under grensen i hele forsinkelsen.
| Ingen last – grense | 10 % | 10 | 70 | – | 50 |
| Ingen last – forsinkelse før feil | 60 min | 60 eller mer | 2 | – | 60 |
| Ikke full last – grense | 80 % | 80 | 0 (av) | – | 0 (av) |
| Ikke full last – periode | 72 t | 72 | – | – | – |
| Henger inne – grense | 10 % | | | – | |
| Henger inne – forsinkelse før feil | 2 min | | | – | |
| Feil tilstand – forsinkelse før feil | 5 min | 5 | 5 | 6 | – |
| Hovedmåler – målt effekt | tom | – | – | tavlas måler | – |
| Hovedmåler – kontaktorens egen last | 0 | – | – | målt sprang | – |
| Minstenivå – laveste godkjente andel | 80 % | 0 (av) | – | 80 | – |
| Minstenivå – forsinkelse før feil | 2 min | | | | |
| Sprangkontroll – teller-hjelper | tom | – | – | én per kontaktor | – |
| Sprangkontroll – antall på rad før feil | 2 | | | | |
| Sprangkontroll – godkjent sprang | 60 % | | | | |
| Sprangkontroll – grense for ikke bestått | 25 % | | | | |

Andre innstillinger: «Utgang (kontaktor)», «Navn i varsel», «Anlegg i varseltittel» (f.eks. Tappevann eller Snøsmelt), «Feil-hjelper», «Feiltekst-hjelper», «Ute av drift», «Måling mangler – forsinkelse før feil» (2 timer), «Vern fra reléet» og «Vern – forsinkelse før feil» (1 min).

**Varsling (Valgfri)**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Pushover destination (valgfri) | pushover | Trengs normalt ikke å justeres. Ved flere ulike grupper kan denne justeres slik at den blir sendt ulikt. |
| Pushover priority | 1 | −2 (Sendes uten varsling), −1 (varsling uten lyd), 0 (Varsel med lyd), 1 (Høy prioritet, rødt varsel, omgår stilleperiode), 2 (nødvarsel som gjentas til det bekreftes). |
| Levetid varsel (timer) | 168 | Hvor lenge skal varslet være synlig før det forsvinner? |
| Pushover priority – «Ikke full last» | 0 | Egen, roligere prioritet for «ikke full last» |
| Fellesrobot (valgfri) | tom | Automasjonen som varsler for hele anlegget. Når den er på, sender ikke denne feilvarsler, påminnelser eller «OK igjen». Krever «Feiltekst-hjelper» |
| Påminnelse på faste ukedager | true | Påminnelse så lenge en feil står. Gjelder bare når denne automasjonen varsler selv |
| Tid og ukedag(er) for planlagt sjekk | Onsdag 09:00 | Når påminnelsen sendes |
| Send varsel når feilen er borte | true | Krever «Feil-hjelper» |
| Send varsel ved manuell kjøring | true | Sett til true for å sende varsel når automasjonen kjøres manuelt. Sett til false for å ikke sende varsel ved manuell kjøring. |

> Levetid sendes til scriptet i timer. Scriptet regner om til sekunder, som er det Pushover bruker.

## 6. Funksjonsbeskrivelse

**Ønsket tilstand**

| Valg | Kontaktoren skal være |
|---|---|
| Alltid PÅ | PÅ hele tiden |
| Følger en entitet | PÅ når entiteten er PÅ, ellers AV |
| Ingen fast tilstand | Ingen mening om av eller på |

**Styring (kun når den er slått på)**

- Alltid PÅ: kontaktoren slås PÅ igjen når den har stått AV i «Feil tilstand – forsinkelse». Nytt forsøk hvert 15. minutt.
- Følger en entitet: kontaktoren kobles inn når entiteten blir PÅ, etter ventetiden, og ut når den blir AV. Står den feil av andre grunner, rettes den.

**Overvåking**

| Sjekk | Vilkår (må vare i sin forsinkelse) |
|---|---|
| Feil tilstand | Kontaktoren står ikke slik ønsket tilstand sier |
| Spole | PÅ, og spoleeffekten er under grensen |
| Ingen last | PÅ, og egen last er under grensen |
| Ikke full last | PÅ, og egen last har ikke nådd full effekt i hele perioden |
| Henger inne | AV, og egen last er over grensen |
| Vern | Reléet melder vern |
| Hovedmåler – minstenivå | PÅ, og hovedmåleren viser under kontaktorens egen last |
| Hovedmåler – sprangkontroll | Flere koblinger på rad uten sprang på hovedmåleren |

**Sprangkontroll**

Kjører bare når automasjonen selv kobler, og hovedmåler, last og teller-hjelper er valgt.

1. Venter «ventetid før innkobling».
2. Leser hovedmåleren fire ganger over 30 sekunder.
3. Kobler kontaktoren.
4. Leser måleren tre ganger til, 10, 20 og 30 sekunder etter.
5. Bestått når selv den forsiktigste tolkningen viser minst «godkjent sprang». Ikke bestått når selv den rauseste tolkningen viser mindre enn «grense for ikke bestått». Ellers uklar.

Feil meldes når telleren når «antall på rad før feil».

## 7. Resultat

| Entitet | Hva skrives |
|---|---|
| Utgang | `on` eller `off`, bare når styring er på |
| Feil-hjelper (valgfri) | PÅ ved feil, AV når kontaktoren er bekreftet OK |
| Feiltekst-hjelper (valgfri) | «OK», eller hva som er feil. Flere feil skilles med « · » |
| Teller-hjelper (valgfri) | Antall koblinger på rad uten sprang |

Er kursen ute av drift, settes feilteksten til «OK» og feil-hjelperen til AV, så den ikke teller som feil noe sted.

## 8. Varsling

**Med fellesrobot** skriver automasjonen bare feilteksten, og fellesroboten varsler (se [README_kontaktor_fellesfeil.md](./README_kontaktor_fellesfeil.md) §8). Feiltekstene er:

| Feil | Tekst |
|---|---|
| Reléet svarer ikke | `Ingen kontakt med reléet` |
| Feil tilstand | `Er av, men skal være på` eller `Er på, men skal være av` |
| Slått på igjen, men ikke bekreftet i orden ennå | `Er på igjen. Venter på at lasten kommer`, eller `Er på igjen. Venter på at målingene er i orden` når lasten ikke måles |
| Spole | `Lav spoleeffekt (0,0 W, normalt 1,7 W)` |
| Ingen last | `Mangler last (0,1 kW, normalt 6,5 kW)` |
| Ikke full last | `Ikke nådd full last på 72 timer (nå 5,9 kW, normalt 8,7 kW)` |
| Henger inne | `Er av, men det måles last (0,5 kW)` |
| Vern | `Reléet melder vern (navn på vernet)` |
| Måling mangler | `Måling mangler (last)`, `(spole)`, `(hovedmåler)` eller flere med « og » |
| Hovedmåler – minstenivå | `Hovedmåler viser mindre enn lasten alene (1,2 kW, lasten er ca. 2 kW)` |
| Hovedmåler – sprangkontroll | `Hovedmåler endrer ikke effekt slik forventet ved inn-/utkobling av snøsmelt. Lasten trekker trolig ikke strøm, eller det er en annen feil med sensorene (planlagt utkobling: 5,9–6,7 kW før og 6,3–7,8 kW etter, forventet ca. 2 kW ned)` |

**Uten fellesrobot**, eller når fellesroboten er slått av, varsler automasjonen selv:

- **Feil:** `🔔 <anlegg> feil - <navn>` med målt verdi og hva som bør sjekkes.
- **Feil fra sprangkontrollen** har to avsnitt. Det første sier hva som er feil, det andre viser målingen:
  - `Hovedmåler endrer ikke effekt slik forventet ved inn-/utkobling av snøsmelt. Lasten trekker trolig ikke strøm, eller det er en annen feil med sensorene.` Ordet «snøsmelt» kommer fra «Anlegg i varseltittel».
  - `Siste måling ved planlagt utkobling: 5,9–6,7 kW før og 6,3–7,8 kW etter. Forventet endring: ca. 2 kW ned.`
  - Verdiene vises i kW når måleren er i W og lasten er minst 1000 W. Mindre laster vises i W.
  - Koblingen er planlagt og er ikke en følge av feilen. Kontaktoren slås ikke av fordi sprangkontrollen melder feil.
- **Påminnelse:** `🔔 <anlegg> feil (påminnelse) - <navn>` på faste ukedager så lenge feilen står. Lav spoleeffekt kommer bare med når den har stått i hele spoleforsinkelsen. Er spolen lav i et øyeblikk, venter sjekken på at den blir normal igjen. Spolen varsles også når lasten er OK, så en feil kan gi både spolevarsel og lastvarsel.
- **OK igjen:** `✅ <anlegg> OK igjen - <navn>` (krever «Feil-hjelper»).
- **Manuell kjøring:** `🔌 <anlegg> - Kontaktor (manuell kjøring)` med status og måleverdier.

## 9. Annet

- Ikke la to automasjoner styre samme utgang.
- Måleverdi og forventet verdi må ha samme enhet (normalt W).
- Kontaktorens last mot hovedmåler settes heller for lavt enn for høyt.
- Sprangkontrollen kan godkjenne feilaktig hvis annet forbruk av samme størrelse slår inn samtidig. Det forsinker bare varselet.
- Med hovedmåler: velg måleren for den tavla kontaktoren står i.
- Feilsensoren i dashbordet bør lese feilteksten i stedet for å regne på målingene selv. Da står grensene bare i roboten.
- Skal en feil fjernes for hånd: sett feilteksten til «OK» og slå av feil-hjelperen.

## 10. Avansert

### 10.1 Forutsettninger

- Home Assistant 2025.11.0 eller nyere.
- En switch-entitet for utgangen.
- `script.varsel_pushover_send_melding_webhome` (fra `blueprints/scripts/varsel_pushover.yaml`).
- Med fellesrobot: `input_text.<bryter-ID uten switch.>_feiltekst`, maks 255 tegn, navn `<navn i varsel> Feiltekst`. Kan brukes alene, uten feil-hjelperen under.
- Valgfritt: `input_boolean.<bryter-ID uten switch.>_ute_av_drift`, navn `<navn i varsel> Ute av drift`. ID-en må være slik, for fellesroboten finner den på navnet.
- Valgfritt: én input_boolean per kontaktor som «Feil-hjelper», og én input_number (0–100, steg 1) som teller for sprangkontrollen.

### 10.2 Eksempler

**Varmtvannsbereder:**
```yaml
alias: Bereder XK1 - Robot
use_blueprint:
  path: surematu/kontaktor_styring_overvaking.yaml
  input:
    output_switch: switch.bereder_xk1
    notify_prefix: Tappevann
    expected_state: alltid_pa
    coil_sensor: sensor.bereder_xk1_spole_effekt
    coil_expected: 2.5
    power_sensor: sensor.bereder_xk1_effekt
    power_full: 9000
    fault_latch: input_boolean.bereder_xk1_feil
```

**Snøsmelt uten egen måler, mot hovedmåler:**
```yaml
alias: Snøsmelt IO (Ute) - Robot
use_blueprint:
  path: surematu/kontaktor_styring_overvaking.yaml
  input:
    output_switch: switch.snosmelt_io_ute
    output_name: Oppkjørsel
    notify_prefix: Snøsmelt
    expected_state: folger
    desired_entity: input_boolean.snosmelt_behov
    control_output: true
    switch_delay_s: 150
    not_on_delay_min: 6
    coil_sensor: sensor.snosmelt_io_ute_effekt_rele
    coil_expected: 2.3
    main_meter_sensor: sensor.strommaler_inntak_effekt
    main_meter_expected: 2000
    main_step_counter: input_number.snosmelt_io_ute_uten_sprang
    fault_latch: input_boolean.snosmelt_io_ute_lastfeil
    fault_text: input_text.snosmelt_io_ute_feiltekst       # feilen i klartekst
    common_robot: automation.snosmelt_robot                # varsler for hele anlegget
    out_of_service: input_boolean.snosmelt_io_ute_ute_av_drift   # valgfri
```

### 10.3 Relevante automasjoner og script

| Blueprint | Formål |
|---|---|
| `kontaktor_overvaking.yaml` | Utgått forgjenger for ren overvåking. Denne blueprinten er bygget på den |
| `snosmelt_styr_utgang.yaml` | Utgått forgjenger for snøsmelt. Hadde i tillegg pådrag med pulsing, som ikke er tatt med her |
| `snosmelt_hent_data.yaml` | Beregner «Snøsmelt behov» |
| `kontaktor_fellesfeil.yaml` | Samler feil fra flere kontaktorer |
| `scripts/varsel_pushover.yaml` | Sender Pushover-varslene |

### 10.4 Beregnede verdier og variabler

| Steg | Variabel | Beskrivelse |
|---|---|---|
| 2 | `trigger_id`, `trigger_text` | Hvorfor automasjonen kjørte |
| 4 | `has_state_check`, `control_active`, `has_coil`, `has_power`, `has_not_full`, `has_protection`, `has_main`, `has_main_min`, `has_main_step` | Hvilke sjekker og funksjoner som er i bruk |
| 5 | `coil_limit`, `no_load_limit`, `not_full_limit`, `stuck_limit`, `main_limit`, `step_ok_limit`, `step_fail_limit` | Grensene regnet ut fra forventet verdi og prosent |
| 6 | `switch_state_start`, `desired_state_start`, `should_be_on_start`, `should_be_off_start` | Tilstanden da kjøringen startet |
| 7 | `planned_action`, `control_attempted`, `step_direction`, `step_measure`, `decision_text` | Hva styringen vil gjøre, og hele vurderingen i én setning |
| 4-B | `common_active`, `own_notify` | Om fellesroboten varsler, eller denne automasjonen |
| 8-A til 8-C | `switch_delay_now_s`, `switch_needed_after_wait` | Ventetid i denne kjøringen, og om utgangen fortsatt skal kobles |
| 8-D1 til 8-D8 | `step_before_1`–`4`, `step_after_1`–`3` | Hver avlesning av hovedmåleren |
| 8-D10 til 8-D13 | `step_min_w`, `step_max_w`, `step_verdict`, `step_count_before`, `step_count_after`, `step_table` | Sikker og største mulige endring, dommen og telleren |
| 8-D15-A | `step_show_kw`, `step_before_text`, `step_after_text`, `step_expected_text` | Om verdiene vises i kW, og målingene slik de står i varselet |
| 8-D15-A | `step_fault_summary`, `step_fault_details`, `step_fault_message` | Varselteksten fra sprangkontrollen: hva som er feil, siste måling, og de to satt sammen |
| 9–10 | `should_be_on`, `should_be_off`, `fault_now_*` | Ønsket tilstand og hvilke feil som står nå |
| 11 | `monitor_table` | Én rad per sjekk: målt verdi mot grense |
| 12 | `main_blocks_ok`, `ok_now` | Om kontaktoren er bekreftet OK |
| 13-B–13-C | `scheduled_coil_waited`, `scheduled_coil_confirmed`, `coil_low_for_lines`, `coil_value_for_lines` | Planlagt sjekk: om lav spoleeffekt ble fulgt i hele forsinkelsen, og om den skal med i påminnelsen |
| 4-C | `out_of_service` | Om kursen er ute av drift. Da avsluttes kjøringen i steg 4-D |
| 9 | `measures_missing`, `measures_missing_h` | Hvilke målinger som mangler, og hvor lenge |
| 17-C | `new_fault`, `measure_fault` | Om det er en ny feil i denne kjøringen |
| 17-D–17-F | `text_types`, `text_new_types`, `text_parts_kept`, `text_parts_new` | Feilteksten per type, hvilke som er nye, og hvilke som fortsatt står |
| 19-B | `ok_confirmed` | Om kontaktoren er bekreftet i orden i denne kjøringen |
| 20-C | `text_after` | Feilteksten som lagres |
| 17-B | `fault_still_stands` | Om feilen fortsatt gjelder når en kjøring som sto i kø kommer til |

### 10.5 Feilhåndtering

| Scenario | Håndtering |
|---|---|
| Ønsket-entiteten er utilgjengelig eller ukjent | Tolkes som AV |
| Utgangen er utilgjengelig | Ingen kommando sendes. Riktig tilstand settes når den kommer tilbake |
| Målesensor utilgjengelig | Ingen feil meldes for den målingen. Sprangkontrollen gir «ingen måling» |
| Ønsket tilstand snur mens automasjonen venter eller måler | Utgangen kobles ikke. Neste kjøring i køen tar den nye tilstanden |
| Ønsket tilstand pulser raskere enn forsinkelsene | Ingen feil meldes i pulsene |
| Annet forbruk endrer seg samtidig med koblingen | Sprangkontrollen blir «uklar». Feil krever flere koblinger på rad |
| Kontaktoren var av eller utilgjengelig, og er slått på igjen | Feilen står til målingene er i orden, med teksten «Er på igjen. Venter på at lasten kommer». Kommer lasten ikke, blir teksten «Mangler last» når forsinkelsen er ute |
| Reléet kommer tilbake fra utilgjengelig, men er av | Feilteksten rettes kl. 08:55, før fellesroboten sender påminnelsen |
| Kontaktoren slås av mens lasten eller spolen mangler | Feilen blir stående til kontaktoren er på igjen og målingen er i orden (bare med feiltekst-hjelper) |
| Feil står allerede når Home Assistant starter | Fanges av oppstartsjekken (feil tilstand, spole, henger inne, vern) |
| Spolemålingen faller til 0 i noen sekunder (Shelly-relé med ca. 1 W spole) | Ingen feil og ingen påminnelse. Planlagt sjekk venter til spolen er normal igjen, eller i hele spoleforsinkelsen. Sett 16.12.2026 på VToppen (RS60 K1–K3, RS52 Q11) |

### 10.6 Varsling og debug info

Korte oppsummeringer av varslene (SMS og app-varsel) bruker bare første avsnitt i meldingen. Nye feiltekster skal derfor si hva som er feil i første avsnitt. Opplysninger som kan leses som en følge av feilen, f.eks. at kontaktoren ble slått av, skal stå i avsnitt to.

Ingen egne debug-varsler. Feilsøking gjøres i sporloggen (Trace). Blueprintet lagrer de 30 siste kjøringene.

| Spørsmål | Se på steg | Variabel |
|---|---|---|
| Hvorfor kjørte den nå? | 2 | `trigger_text` |
| Hvorfor ble utgangen koblet, eller ikke rørt? | 7 | `decision_text` |
| Hva viste hovedmåleren før og etter kobling? | 8-D13 | `step_table` |
| Hva sto i varselet fra sprangkontrollen? | 8-D15-A | `step_fault_message` |
| Hvorfor står det denne feilteksten? | 17-E, 17-F og 20-C | `text_types`, `text_parts_after`, `text_after` |
| Hvem varsler? | 4-B | `common_active` |
| Hva var målt, og hva var grensen? | 11 | `monitor_table` |
| Hvorfor kom spolen med (eller ikke) i påminnelsen? | 13-C | `scheduled_coil_confirmed` |

### 10.7 Forskjeller fra de to forgjengerne

| Fra | Endring |
|---|---|
| `kontaktor_overvaking` | «Slå kontaktoren PÅ igjen automatisk» heter nå «Styr utgangen etter ønsket tilstand». «Forventet tilstand» heter «Ønsket tilstand» og har fått «Følger en entitet». Triggeren `fault_not_on` heter `fault_wrong_state` |
| `snosmelt_styr_utgang` | «Snøsmelt behov» velges som «Ønsket tilstand – entitet». «Effekt – forventet last» heter «Last – full effekt», og «Last – laveste godkjente andel» 70 % settes som «Ingen last – grense». «Delt måler» heter «Hovedmåler». Pådrag, periode og offset finnes ikke |

### 10.8 Testet og ikke testet

Testet 15.12.2026 i Home Assistant med prøve-entiteter (prøvebryter, prøve-hovedmåler og ønsket-entitet):

- Styring med egen lastmåler, uten hovedmåler: inn etter tilfeldig ventetid, ut med en gang, og «ingen last» når lasten manglet.
- Innkobling med sprang på hovedmåleren: bestått, telleren 0.
- Ut- og innkobling uten sprang: ikke bestått to ganger, telleren 2, feil-hjelperen PÅ.
- Minstenivå: feil når hovedmåleren lå under grensen i hele forsinkelsen.
- En feil fra hovedmåleren ble stående selv om kontaktoren ellers var i orden, og gikk bort etter en bestått kobling.

Ikke testet: oppstartsjekken med «Følger en entitet», «feil tilstand» over 5 minutter, retting etter manuell betjening, og ventetid før innkobling på et anlegg i drift.

### 10.9 Endret i 2026.12.07 (19.12.2026)

- Ny feiltekst «Er på igjen. Venter på at lasten kommer». Før sto det «Er av, men skal være på» til lasten kom eller «Mangler last» slo inn (60 minutter for beredere), selv om kontaktoren var på.
- Bare tekst. Når det varsles og når feilen går bort er som før. Krever fellesrobot 2026.12.04, ellers sendes det et ekstra varsel når teksten endrer seg. Hent derfor inn fellesroboten først.
- Testet i en egen Home Assistant (2026.10.4): bereder og snøsmelt, med og uten last, spolefeil i tillegg, reléet borte igjen mens den venter, behovet går av, og onsdagspåminnelse.

### 10.10 Endret i 2026.12.06 (19.12.2026)

- Nytt valg «Ute av drift». Uten det virker alt som før.
- Ny sjekk «Måling mangler» (2 timer, 0 = av). Manglet målingen allerede da Home Assistant startet, fanges den av sjekken hvert 15. minutt (med styring) eller kl. 08:55 (med feiltekst).
- Testet i en egen Home Assistant (2026.10.4): ute av drift for bereder og snøsmelt, robot av og på imens, slått på for hånd, i drift igjen, måling borte kort og lenge, måling som mangler fra start, og hele reléet borte.

### 10.11 Endret i 2026.12.05 (19.12.2026)

- Bare tekst: valget «Alltid PÅ» sier nå at roboten bare slår på kontaktoren når «Styr utgangen etter ønsket tilstand» er på.

### 10.12 Endret i 2026.12.04 (19.12.2026)

- Nye valg: «Feiltekst-hjelper» og «Fellesrobot». Uten dem virker alt som før.
- Testet i en egen Home Assistant (2026.10.4) med prøve-entiteter, se [README_kontaktor_fellesfeil.md](./README_kontaktor_fellesfeil.md) §10.7.

## 11. Dokumentasjon

- Blueprint: https://github.com/surematu/WebHomeHelpFiles/blob/main/blueprints/automation/kontaktor_styring_overvaking.yaml
- Forgjengere: https://github.com/surematu/WebHomeHelpFiles/blob/main/README_kontaktor_overvaking.md og https://github.com/surematu/WebHomeHelpFiles/blob/main/README_snosmelt_styr_utgang.md
- Template-trigger: https://www.home-assistant.io/docs/automation/trigger/#template-trigger
