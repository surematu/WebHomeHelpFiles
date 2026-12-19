# Kontaktor – Fellesfeil varsel (fellesrobot)

## 1. Formål

Fellesrobot som varsler for ett anlegg, f.eks. snøsmelting eller tappevann. Den brukes sammen med «Kontaktor - Styring og overvåking», som er én robot per kurs (kontaktor). Robotene per kurs finner feilene. Fellesroboten sender alle varslene: ny feil med en gang, én samlet påminnelse annenhver dag, og når det er i orden igjen.

Den kan brukes med én kurs eller mange, og er lik for alle anlegg. Lag én per anlegg: én for snøsmelting og én for tappevann.

Valgfritt kan den også varsle **andre feil** på anlegget enn kursene, f.eks. kaldt varmtvann, varmepumpe som ikke leverer varme, eller at styringen av snøsmeltingen er av.

## 2. Eksempler på bruk

### 2.1 En kurs får feil (påminnelse annenhver dag)

| Når | Varsel | Synlig til |
|---|---|---|
| 1. januar kl. 10 | Ny feil, med en gang | 3. januar kl. 09:00 |
| 3. januar kl. 09 | Påminnelse | 5. januar kl. 09:00 |
| 5. januar kl. 09 | Påminnelse | 7. januar kl. 09:00 |

Hvert varsel er synlig til det neste kommer. Kommer feilen kl. 13, blir første påminnelse likevel 3. januar kl. 09:00.

### 2.2 Ny feil mens en annen står

XK3 har stått i feil lenge. Så får XK7 feil. Varselet kommer med en gang, med den nye feilen først og XK3 under «Fra før». Neste påminnelse regnes fra dette varselet.

### 2.3 En hel tavle mister kontakten

Seks releer mister kontakten omtrent samtidig. Roboten venter 60 sekunder og sender ett varsel: «6 nye feil:» med én linje per kurs.

### 2.4 En robot skrus av (kursen i manuell)

Roboten for K1 skrus av. Etter 1 minutt kommer «🔔 Snøsmelt - I manuell». Når den skrus på igjen, kommer «K1 er i automatikk igjen».

## 3. FAQ – Ofte stilte spørsmål

**Varsler robotene per kurs også?**
Nei, ikke når de er koblet til fellesroboten. De finner feilen og skriver den i feilteksten. Er fellesroboten slått av, varsler de selv som reserve.

**Får jeg nytt varsel hver gang en måleverdi endrer seg?**
Nei. Bare når det kommer en ny type feil på en kurs. Tallene står i parentes, og roboten ser på teksten foran.

**Kommer alle varslene på nytt etter en omstart?**
Nei. Roboten husker hva den har varslet om.

**Hvorfor forsvinner ikke «mangler last» når snøsmeltingen stopper?**
En varmekabel som ikke trekker strøm, er like ødelagt når den er slått av. Feilen står til kursen har vært på og lasten er målt i orden.

**Hvorfor én for snø og én for vann?**
Da sier tittelen hva det gjelder, «Tilbake i normal drift» gjelder bare det ene, og de kan ha ulike mottakere. Med samme klokkeslett kommer påminnelsene likevel samtidig.

## 4. Hva slags info trengs

- En feiltekst-hjelper per kurs, som roboten for kursen skriver i.
- Robotene per kurs.
- To hjelpere for anlegget: «Feil sist varslet» og «Varslede feil».
- Valgfritt: sensorer for andre feil.
- Scriptet `script.varsel_pushover_send_melding_webhome`.

## 5. Innstillinger

**Hovedinnganger**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Feiltekst per kurs | – | Feiltekst-hjelperen til hver kurs. Én eller flere. «OK» betyr ingen feil |
| Roboter per kurs | tom | Robotene fra «Kontaktor - Styring og overvåking». Er én av, meldes kursen som «i manuell» |
| Andre feil (valgfri) | tom | Feilsensorer for annet enn kursene. Varsles når én er PÅ i 1 minutt. Forsinkelsen legges i sensoren |
| Feil sist varslet | – | Dato og tid. Brukes til å regne ut neste påminnelse. 2000-01-01 00:00 = ikke varslet |
| Varslede feil | – | Tekst-hjelper, maks 255 tegn. Husker hva det er varslet om. Skal ikke endres for hånd |
| Anlegg i varseltittel | Kontaktor | F.eks. «Tappevann» gir «🔔 Tappevann - Fellesfeil» |

**Varsling (Valgfri)**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Pushover destination (valgfri) | pushover | Trengs normalt ikke å justeres. Ved flere ulike grupper kan denne justeres slik at den blir sendt ulikt. |
| Pushover priority | 1 | −2 (Sendes uten varsling), −1 (varsling uten lyd), 0 (Varsel med lyd), 1 (Høy prioritet, rødt varsel, omgår stilleperiode), 2 (nødvarsel som gjentas til det bekreftes). Gjelder ny feil, påminnelse og «Tilbake i normal drift». «OK igjen» for én kurs og «ikke nådd full last» sendes med 0 |
| Påminnelse – hvor ofte (dager) | 2 | Påminnelsen kommer så mange dager etter forrige varsel |
| Påminnelse – klokkeslett | 09:00 | Bruk det samme for alle anlegg, så de kommer samtidig |
| Send varsel når en robot er slått av (manuell) | true | Er den av, står kursen bare i påminnelsen |
| Send varsel når feilen er borte | true | «OK igjen» og «Tilbake i normal drift» |
| Send varsel ved manuell kjøring | true | Sett til true for å sende varsel når automasjonen kjøres manuelt. Sett til false for å ikke sende varsel ved manuell kjøring. |

> Levetiden settes ikke. Den regnes ut, så varselet er synlig til neste påminnelse kommer.

## 6. Funksjonsbeskrivelse

| Når | Trigger | Hva skjer |
|---|---|---|
| Feilteksten for en kurs endres | `fault_text` | Venter 60 sekunder, og varsler om alle nye feil samlet |
| En robot er av i 1 minutt | `robot_off` | «I manuell» |
| En robot er på igjen i 1 minutt | `robot_on` | «I automatikk igjen» hvis kursen er i orden |
| En av «Andre feil» er PÅ eller AV i 1 minutt | `other_fault` | Ny feil, eller «OK igjen» |
| Klokka er 09:00 | `reminder` | Påminnelse hvis det har gått nok dager siden forrige varsel |
| Home Assistant starter | `ha_start` | Venter 3 minutter og sammenligner |
| Automasjonen skrus på | `automation_enabled` | Sammenligner med en gang |

Ved hver kjøring lages en tabell over alle kursene. Den sammenlignes med det som er varslet før. Det som er nytt, varsles. Det som er borte, meldes som i orden.

Påminnelsen kommer når datoen er minst så mange dager etter forrige varsel som valgt. Var Home Assistant nede kl. 09:00, sendes den ved neste kjøring etterpå.

## 7. Resultat

| Entitet | Hva skrives |
|---|---|
| Feil sist varslet | Tidspunkt for siste varsel om feil, eller 2000-01-01 00:00 når alt er i orden |
| Varslede feil | Korte koder for feilene det er varslet om. Bare «k» når alt er i orden |

## 8. Varsling

**Ny feil:** `🔔 Snøsmelt - Fellesfeil`

```
Ny feil på Snø Q5-6 (RS52): Mangler last (0,1 kW, normalt 2,6 kW).

Fra før:
- Snø K1 (RS60): Ingen kontakt med reléet

Neste påminnelse: søndag 3.1. kl. 09:00 hvis feilen står.
```

Flere samtidig: `3 nye feil:` med én linje per kurs.

**I manuell:** `🔔 Snøsmelt - I manuell`

```
Snø K1 (RS60) er i manuell. Roboten er slått av, så kursen styres og overvåkes ikke.

Neste påminnelse: …
```

**Påminnelse:** `🔔 Tappevann - Fellesfeil (påminnelse)`

```
3 feil står fortsatt:
- VVB XK3 (RS60): Er av, men skal være på
- VVB XK4 (RS60): Er av, men skal være på
- RS50-54 Varmepumpe: Leverer ikke varme (tur VP 19 °C, sirkulasjon 19 °C)

Neste påminnelse: …
```

**Én kurs i orden:** `✅ Tappevann OK igjen - VVB XK7 (RS60)`, med hva som fortsatt er feil.

**Alt i orden:** `✅ Snøsmelt - Tilbake i normal drift`, med hvilken kurs som ble i orden.

**Manuell kjøring:** `🔔 Snøsmelt - Fellesvarsel (manuell kjøring)` med status for alle kursene.

## 9. Annet

- Navn på automasjonen: «<Anlegg> - Robot», f.eks. «Snøsmelt - Robot» og «Tappevann - Robot».
- Navnet i varselet er navnet på feiltekst-hjelperen uten «Feiltekst». «(+RS60=433.001-XO01.1)» forkortes til «(RS60)».
- På dashbordet vises feilteksten i en rød boks under kursen, og «I manuell» i en gul boks. Se eksempel-dashbordene.
- For snøsmelting: slå av «Send varsel ved feil» i «Snøsmelt - Hent data». Ellers varsles det dobbelt.

## 10. Avansert

### 10.1 Forutsettninger

- Home Assistant 2025.11.0 eller nyere.
- «Kontaktor - Styring og overvåking» 2026.12.04 eller nyere.
- Per kurs: `input_text.<bryter-ID uten switch.>_feiltekst`, maks 255 tegn, navn `<navn i varsel> Feiltekst`.
- Per anlegg: `input_datetime.<anlegg>_feil_sist_varslet` (dato og tid) og `input_text.<anlegg>_varslede_feil` (maks 255 tegn).
- Robotene må ha entitets-ID `automation.<bryter-ID uten switch.>_robot`. Da finner fellesroboten riktig navn når en robot er av.
- `script.varsel_pushover_send_melding_webhome` 2026.08.01 eller nyere.

### 10.2 Eksempler

```yaml
alias: Snøsmelt - Robot
use_blueprint:
  path: surematu/kontaktor_fellesfeil.yaml
  input:
    fault_texts:
      - input_text.tavle_rs60_sno_k1_rs60_433_001_xo01_1_feiltekst
      - input_text.tavle_rs60_sno_k2_rs60_433_001_xo01_2_feiltekst
      # … én per kurs (kan være bare én)
    robots:
      - automation.tavle_rs60_sno_k1_rs60_433_001_xo01_1_robot
      - automation.tavle_rs60_sno_k2_rs60_433_001_xo01_2_robot
    other_faults:                                   # valgfri
      - binary_sensor.snosmelt_styring_feil
    fault_notified: input_datetime.snosmelt_feil_sist_varslet
    fault_memory: input_text.snosmelt_varslede_feil
    notify_prefix: Snøsmelt
```

I hver robot per kurs:

```yaml
    fault_text: input_text.tavle_rs60_sno_k1_rs60_433_001_xo01_1_feiltekst
    common_robot: automation.snosmelt_robot
```

**Ny kurs:** lag feiltekst-hjelperen, sett de to linjene i roboten for kursen, og legg til hjelperen og roboten i listene over.

**Innlegging uten at noen får varsel:** sett `pushover_destination: ""` i fellesroboten. Koble robotene, skru hver av dem av og på én gang, og vent til «Varslede feil» er fylt ut. Ta så bort `pushover_destination`. Feil som sto fra før, kommer da først i neste påminnelse.

**Andre feil med forklaring:** lag en sensor som heter det samme som feilsensoren med «tekst» bak, f.eks. `binary_sensor.tappevann_rs50_54_varmepumpe_feil` → `sensor.tappevann_rs50_54_varmepumpe_feiltekst`. Mangler den, står det «Har feil». Eksempler ligger i [packages/kontaktor_overvaking_status_eksempel.yaml](./packages/kontaktor_overvaking_status_eksempel.yaml) og [packages/snosmelt_fellesfeil_eksempel.yaml](./packages/snosmelt_fellesfeil_eksempel.yaml).

### 10.3 Relevante automasjoner og script

| Blueprint | Formål |
|---|---|
| `kontaktor_styring_overvaking.yaml` | Robot per kurs. Styrer, måler, finner feilen og skriver feilteksten |
| `snosmelt_hent_data.yaml` | Avgjør når snøsmeltingen skal gå. Varsler ikke om feil når fellesroboten brukes |
| `scripts/varsel_pushover.yaml` | Sender Pushover-varslene |

### 10.4 Beregnede verdier og variabler

| Steg | Variabel | Beskrivelse |
|---|---|---|
| 2 | `trigger_id`, `trigger_text`, `trigger_entity` | Hvorfor den kjørte |
| 3 | `trigger_age_s`, `collect_s` | Hvor gammel endringen er, og hvor lenge kjøringen venter for å samle feil |
| 5 | `circuit_table` | Én rad per kurs: navn, status (feil, manuell, ok, ukjent) og feiltekst |
| 6 | `other_table` | Det samme for andre feil |
| 7 | `fault_codes` | Kode per feil som står nå: 4 tegn for kursen og 2 for typen feil (`mm` = manuell) |
| 8 | `codes_before`, `codes_now` | Det som er varslet, og det som står nå |
| 9 | `rows_marked` | Tabellen med «ny», «star», «i orden igjen» eller «ukjent, sto fra før» på hver rad |
| 11 | `days_since_notified`, `reminder_due`, `next_reminder_text`, `alert_ttl_hours` | Om det er tid for påminnelse, når den neste kommer, og levetiden på varselet |
| 12 | `send_new`, `send_reminder`, `send_ok`, `all_ok`, `decision_text` | Hva som sendes, og hele vurderingen i én setning |
| 19 | `memory_after` | Det som lagres i «Varslede feil» |

### 10.5 Feilhåndtering

| Scenario | Håndtering |
|---|---|
| En hjelper eller robot er utilgjengelig et øyeblikk (omlasting) | Status «ukjent»: verken ny feil eller «OK igjen» |
| En robot er utilgjengelig i over 1 minutt | Regnes som «i manuell» |
| Mange feil på samme tid | Samles i ett varsel. Kjøringene som står i kø bak, finner ingenting nytt |
| «Ingen kontakt med reléet» blir til «er av» | Samme type feil, ikke nytt varsel |
| Lav spole i tillegg til manglende last | To typer feil på samme kurs. Den andre varsles også |
| Pushover-scriptet feiler | Feilen lagres ikke som varslet, og prøves igjen ved neste kjøring |
| Fellesroboten er av | Robotene per kurs varsler selv |
| Over 42 feil samtidig | Det er ikke plass til flere i «Varslede feil». De som ikke får plass, kan bli varslet flere ganger |

### 10.6 Varsling og debug info

Ingen egne debug-varsler. Se `decision_text` i steg 12 og `rows_marked` i steg 9 i sporloggen. Kjør automasjonen manuelt for å få status på Pushover.

Første avsnitt i meldingen handler bare om det som er nytt. Det er det korte oppsummeringer (SMS og app-varsel) bruker.

### 10.7 Testet og ikke testet

Testet 19.12.2026 i en egen Home Assistant (2026.10.4) med prøve-entiteter og framskutt klokke: regelen i 2.1, flere feil samtidig (opptil 15 kurser), ny feil mens andre står, to feil på samme kurs, robot av og på, omlasting av robotene, reserve når fellesroboten er av, én kurs med hovedmåler, innlegging med gammel feil, og at styringen kobler som før.

I drift fra 19.12.2026 på to anlegg: ett med én snøsmeltkurs, og ett med 11 kurser for tappevann og 15 for snøsmelt. Ekte varsler er ikke sett i drift ennå.

### 10.8 Endret fra 2026.12.00

| Før | Nå |
|---|---|
| Robotene per kontaktor varslet om ny feil, fellesroboten bare om robot av og andre feil | Fellesroboten sender alt |
| Påminnelse 24 timer etter forrige varsel | Annenhver dag kl. 09:00 |
| `common_fault` og `common_fault_reason` | Utgått. Erstattet av `fault_texts` |
| `feilvarsel_timer` | Utgått. Erstattet av `reminder_days` og `reminder_time` |
| – | Ny påkrevd hjelper: `fault_memory` |

## 11. Dokumentasjon

- Blueprint: https://github.com/surematu/WebHomeHelpFiles/blob/main/blueprints/automation/kontaktor_fellesfeil.yaml
- Robot per kurs: https://github.com/surematu/WebHomeHelpFiles/blob/main/README_kontaktor_styring_overvaking.md
- Installasjon på nytt anlegg: https://github.com/surematu/WebHomeHelpFiles/blob/main/README_kontaktor_installasjon.md (tappevann) og https://github.com/surematu/WebHomeHelpFiles/blob/main/README_snosmelt_installasjon.md (snøsmelting)
