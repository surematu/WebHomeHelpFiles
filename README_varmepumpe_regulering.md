# Varmepumpe (Rom) Robot – Automatisk regulering av varmepumpe-settpunkt

## 1. Formål

Denne automasjonen regulerer varmepumpe-settpunktet kontinuerlig og automatisk, basert på hvor mye varme (eller kjøling) rommet faktisk trenger.

Målet er at varmepumpen alltid leverer akkurat passe – ikke for mye og ikke for lite – slik at romtemperaturen holdes stabilt nær ønsket nivå.

Automasjonen kan i tillegg:
- Styre en panelovn som supplement til varmepumpen ved høyt varmebehov
- Bytte mellom varme og kjøling basert på årstid (krever driftsmodus-automasjonen)
- Regulere viftehastigheten på varmepumpen
- Synkronisere en valgfri sekundær varmepumpe-entitet etter primær
- Sende debug-varsler ved endringer (av som standard)

## 2. Eksempler på bruk

- **Romtemperatur er for lav:** Romreguleringen (TRV/termostat) rapporterer 80 % pådrag. Automasjonen setter varmepumpen høyt – f.eks. 25 °C – for å varme rommet raskest mulig.
- **Romtemperatur nær settpunktet:** Pådrag er 30 %. Varmepumpen settes til et moderat nivå, og panelovnen holdes av.
- **Sommer, kjøling:** Driftsmodus er SOMMER. Automasjonen inverterer logikken – høyt kjøle-pådrag gir lavt settpunkt på varmepumpen (mer kjøling).
- **Kaldt rom med panelovn:** Pådrag er 75 %. Varmepumpen er på maks, og panelovnen slippes gradvis til som supplement.
- **Overgangssituasjon vinter:** Det er 28 °C inne og VINTER-modus. En nødoverkobling starter kjøling midlertidig.
- **Vifte boost:** Rommet trenger mye varme. Viften settes til `high` for å flytte mer varm luft raskere ut i rommet.

## 3. FAQ – Ofte stilte spørsmål

**Hva er «pådrag»?**
Pådrag er et signal (0–100 %) fra den overordnede romreguleringen som forteller hvor mye varme (eller kjøling) rommet trenger. 0 % betyr at rommet er varmt nok. 100 % betyr maksimalt behov.

**Hva er «settpunkt»?**
Settpunkt er temperaturen varmepumpen settes til. Høyere settpunkt = mer varme. Lavere settpunkt = mer kjøling.

**Hva er «rom-climate»?**
Det er den overordnede reguleringsenheten (f.eks. en TRV eller smart termostat) som beregner pådragssignalet. Automasjonen leser signalet derfra og setter varmepumpen deretter.

**Trenger jeg driftsmodus-automasjonen?**
Nei, kjøling er valgfri. Uten kjøling aktivert kjøres varmepumpen alltid i varmemodus. Kjøling krever at `driftsmodus_varme_kjoling_automatisk`-blueprinten er installert.

**Hva er panelovn-funksjonen?**
Panelovnen (varme-climate) er et supplement til varmepumpen. Den aktiveres gradvis når pådrag er over en terskel (standard 60 %) – men kun etter at varmepumpen faktisk har rampet opp til minst 80 % av sin kapasitet. Unntak: er varmepumpen `unknown`/`unavailable` i Home Assistant, tar panelovnen over med en gang og får hele pådraget.

**Hva brukes «Temperaturspenn for panelovn 0–100 %» til?**
Den bestemmer hvor raskt climate-panelovnen skal trappes opp når rommet ligger under settpunkt. Lav verdi gjør at panelovnen reagerer raskt hvis varmepumpa bruker tid. Høy verdi gir roligere opptrapping. Den slår ikke av panelovn-funksjonen alene – for å deaktivere panelovn-styring må varme-utgangene stå tomme eller robot-bryteren for varme slås AV (`MANUELL`).

**Hvorfor ha både primær og sekundær varmepumpe-entitet?**
Primær brukes alltid først. Sekundær kan brukes som reserve eller når den støtter funksjoner som primær entitet ikke støtter, for eksempel enkelte viftevalg.

**Er debug-varsler aktivert?**
Nei, debug-varsler (Pushover) er av som standard. Aktiver med innstillingen «Aktiver debug-varsling».

## 4. Hva slags info trengs

- **Rom-climate** (overordnet): climate-entitet som gir pådragssignal og settpunkt (obligatorisk)
- **Robot varmepumpe**: valgfri av/på-bryter (eller eldre AUTO/MANUELL-velger) for å stoppe automatisk styring av varmepumpe
- **Robot varme**: valgfri av/på-bryter (eller eldre AUTO/MANUELL-velger) for å stoppe automatisk styring av varme-utganger
- **Varmepumpe-climate** (varmepumpe): climate-entiteten som styres (obligatorisk)
- **Varmepumpe-climate sekundær**: valgfri ekstra climate-entitet som synkes etter primær
- **Varmepumpe minimum settpunkt (valgfri overstyring)**: valgfri manuell nedre skrivegrense (tom = av)
- **Varmepumpe maksimum settpunkt (valgfri overstyring)**: valgfri manuell øvre skrivegrense (tom = av)
- **Varme-climate** (panelovn): valgfri climate-entitet som supplement (valgfri)
- **Utgang - Varme utgang digital (switch)**: valgfri switch-entitet som alternativ eller supplement til climate-panelovn (valgfri)
- **Utgang - Varme pådrag panelovn** (`input_number`): valgfri prosent-utgang 0–100 % for ekstern syklusstyring (valgfri)
- **`input_select.driftsmodus_vinter_sommer`**: kreves kun om kjøling er aktivert

## 5. Innstillinger

### Varme (overordnet climate + vendere)

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Klima - Overordnet styring for rom (Versatile Thermostat) | – | Overordnet climate som leverer settpunkt, romtemp og pådrag (`power_percent`) |
| Robot varmepumpe - av/på-bryter eller AUTO/MANUELL | (tomt) | Valgfri. Av/på-bryter (`input_boolean`, anbefalt) eller `input_select` med AUTO/MANUELL. PÅ, `AUTO` eller tom = automasjonen styrer varmepumpe. AV eller `MANUELL` = ingen skriv til varmepumpe |
| Robot varme - av/på-bryter eller AUTO/MANUELL | (tomt) | Valgfri. Av/på-bryter (`input_boolean`, anbefalt) eller `input_select` med AUTO/MANUELL. PÅ, `AUTO` eller tom = automasjonen styrer panelovn/switch/prosent-utgang. AV eller `MANUELL` = ingen skriv til varme-utganger |
| Pådrag-grense varmepumpe / panelovn (%) | 60 | Delingspunkt mellom varmepumpe og panelovn. Fra 0–60 % brukes hele pådraget på varmepumpa. Over grensen kan panelovn få resten, men først når varmepumpa faktisk har nådd minst 80 % av sin egen varmekurve |

### Varmepumpe

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Climate - Varmepumpe | – | Primær climate-entitet som automasjonen alltid styrer først |
| Climate - Varmepumpe sekundær | (tomt) | Valgfri sekundær climate-entitet som sjekkes 30 sekunder etter primær. Hvis ønsket modus, settpunkt eller vifte fortsatt mangler der, skrives endringen også til sekundær |
| Varmepumpe minimum settpunkt (valgfri overstyring) | (tomt) | Valgfri manuell minimumsgrense for settpunkt-skriving. Brukes hvis rapportert `min_temp` ikke stemmer, eller for ekstra begrensning. Effektiv minimum blir strengeste verdi: `max(rapportert min_temp, manuell minimum)` |
| Varmepumpe maksimum settpunkt (valgfri overstyring) | (tomt) | Valgfri manuell maksimumsgrense for settpunkt-skriving. Brukes hvis rapportert `max_temp` ikke stemmer, eller for ekstra begrensning. Effektiv maksimum blir strengeste verdi: `min(rapportert max_temp, manuell maksimum)` |
| Maks endring per kjøring | 1 °C | Størst tillatt settpunkt-endring pr. kjøring (hindrer brå hopp) |
| Grader under settpunkt ved 0 % pådrag | −4 °C | Varmepumpe-settpunkt relativt til basissettpunkt ved lavt pådrag |
| Grader over settpunkt ved 100 % pådrag | +3 °C | Varmepumpe-settpunkt relativt til basissettpunkt ved høyt pådrag |

### Vifte

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Vifte boost | false | Aktiver automatisk vifteregulering når varmepumpa trenger hjelp til å flytte mer luft. Eksempel: frost-preset eller høyt pådrag kan gi `high`, mens lavt pådrag kan gi `medium` |

### Kjøling (valgfri funksjon)

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Aktiver kjøling | false | Aktiver sesongbasert bytte mellom varme og kjøling |
| SOMMER – hysterese kjøling av (°C) | 1 | I SOMMER (kjøling), med tvungen varme aktiv: Endre tilbake til kjøling når romtemp stiger over settpunkt + hysterese (eks. settpunkt 20, hysterese 1: tilbake til kjøling ved 21) |
| VINTER – hysterese kjøling av (°C) | 1 | I VINTER (varme), med tvungen kjøling aktiv: Endre tilbake til varme når romtemp faller under settpunkt + hysterese (eks. settpunkt 21, hysterese 0,5: tilbake til varme ved 21,5 – eller ved 21 hvis hysterese = 0) |
| SOMMER – tvungen varme-terskel (°C) | 2 | I SOMMER-modus (kjøling): Endre til varme når temperatur i rommet er så mange grader under eller lik aktuelt settpunkt |
| VINTER – tvungen kjøle-terskel (°C) | 2 | I VINTER-modus (varme): Endre til kjøling når temperatur i rommet er så mange grader over eller lik aktuelt settpunkt |

### Panelovn

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Climate - Varme | (tomt) | Valgfri panelovn climate-entitet som supplement ved høyt pådrag |
| Temperaturspenn for panelovn 0–100 % (°C) | 2,0 | Hvor mange grader under settpunkt som skal til før climate-panelovnen er på 100 %. Lav verdi = rask og aggressiv hjelp hvis varmepumpa er treg. Høy verdi = roligere opptrapping. Dette er ikke en av/på-bryter for panelovn-funksjonen |
| Utgang - Varme utgang digital (switch) | (tomt) | Valgfri switch-entitet for fast trinnstyring i stedet for eller i tillegg til climate |
| Utgang - Varme pådrag panelovn (input_number) | (tomt) | Valgfri prosent-utgang (0–100 %) for ekstern styring med egen syklustid |

### Varsling (Valgfri)

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Aktiver debug-varsling | false | Aktiver Pushover-varsler ved endringer |
| Send varsel ved manuell kjøring | true | Sender varsel når automasjonen kjøres manuelt |
| Pushover destination | pushover | Mottakergruppe |
| Pushover prioritet | −1 | Prioritet for debug-varsler |
| Levetid varsel (timer) | 6 | Levetid for varsler (6 timer = 21600 sekunder) |

## 6. Funksjonsbeskrivelse

Automasjonen kjøres hvert 10. minutt, ved endringer i settpunkt eller driftsmodus, og med en gang når en robot-bryter slås PÅ igjen:

> **Merk:** Laster (panelovn/switch) vurderes hvert **10. minutt**. Switch følger samtidig en fast **30-minutters syklus** (3 slot à 10 min) som er låst til klokkeslett (veggklokke), ikke til tidspunktet panelovn blir aktiv. Trenger du annen syklustid, bruk prosent-utgangen i [9.4](#94-panelovn-prosent-utgang-alternativ-til-switch) og styr syklusen eksternt.
> Slot-grensene ligger fast på klokkeslett (:00, :10, :20, :30, :40, :50). Hvis panelovn blir aktiv midt i en slot, kan første slot bli kortere/lengre før normal rytme fortsetter ved neste slot-grense.
> Eksempel: blir panelovn aktiv kl. 10:07, varer første slot bare til 10:10 før vanlig 10-min rytme tar over.

1. Leser robot-bryterne / AUTO/MANUELL-venderne (tomt tolkes som auto)
2. Leser pådragssignal fra rom-climate (`power_percent`, ellers 50 % fallback)
3. Klipper beregnet pådrag til gyldig område (0–100 %)
4. Bestemmer modus: varme eller kjøling (se kjølelogikk nedenfor)
5. Beregner settpunkt fra pådrag via en lineær kurve mellom `basis+grader_under_min` og `basis+grader_over_maks`
6. Begrenser med effektive skrivegrenser (strammeste kombinasjon av rapportert `min_temp/max_temp` og eventuelle manuelle overstyringer)
7. Begrenser endringen til maks ±`maks_endring_per_kjoring` fra nåværende settpunkt (ramp)
8. Runder av til heltall eller halvt grad
9. Oppdaterer varmepumpa kun hvis settpunkt eller modus faktisk endres, og kun når robot-bryteren for varmepumpe er PÅ (eller venderen står i AUTO). Hvis varmepumpa er `unknown` eller `unavailable`, hoppes all skriving til varmepumpa og tilhørende debug-varsel over, men en valgfri manuell kjøring kan fortsatt sende eget Pushover-varsel som sier at varmepumpa er utilgjengelig. **Ved bytte mellom varme og kjøling skrives settpunktet ikke samme kjøring – modus får sette seg først.**
10. Styrer panelovnen (climate og/eller switch) proporsjonalt basert på temperaturunderskudd og pådrag (hvis konfigurert), og kun når varme-vender står i AUTO
11. Justerer viftehastighet (hvis aktivert og varmepumpe-vender står i AUTO)
12. Hvis sekundær varmepumpe-entitet er satt, sjekkes den 30 sekunder etterpå og manglende modus/settpunkt/vifte skrives dit også

**Kjølelogikk (krever driftsmodus-automasjonen):**

Modus bestemmes basert på `preset_mode` fra overordnet climate (rom_climate):

| Preset | Modus |
|--------|-------|
| `frost` | Alltid `heat` |
| `shedding` (Versatile Thermostat nedstengning) | Alltid `heat` |
| `none` (ingen aktiv preset – bruker har satt modus direkte) | Ingen endring – bruker styrer hvac-modus selv. Unntak: er modus `off`, settes den til `heat` |
| `eco`, `comfort`, `boost` | Automatisk logikk (VINTER/SOMMER + hysterese, se nedenfor) |

- **VINTER-modus (eco/comfort/boost):** kjøler normalt ikke. Nødoverkobling slår inn ved romtemp > settpunkt + terskel.
- **SOMMER-modus (eco/comfort/boost):** kjøler normalt. Tvungen varme slår inn ved romtemp < settpunkt − terskel.

### 6.1 Vifte boost

Formålet er å hjelpe varmepumpa med å flytte varme raskere ut i rommet når behovet er stort.

- **Frost-preset:** vifte settes til `high`
- **Pådrag 0–30 %:** vifte settes til `medium`
- **Pådrag over 50 %:** vifte settes til `high`
- **Mellom 31 og 50 %:** vifte beholdes uendret

Eksempel: Hvis rommet er mye kaldere enn ønsket og pådraget blir 80 %, økes viften til `high` for å spre varmen raskere.

## 7. Resultat

- **Varmepumpe-climate** (varmepumpe): settpunkt og modus (heat/cool) oppdateres ved behov når varmepumpe-vender er `AUTO` og entiteten er tilgjengelig. Ved bytte mellom varme og kjøling skrives **kun modus** – settpunktet holdes til neste kjøring.
- **Varmepumpe-climate sekundær** (valgfri): sjekkes 30 sekunder etter primær og får manglende modus/settpunkt/vifte skrevet ved behov når sekundær entitet er tilgjengelig, også hvis primær er utilgjengelig
- **Varme-climate** (panelovn): settpunkt oppdateres proporsjonalt når varme-vender er `AUTO`
- **Utgang - Varme utgang digital (switch)**: styres i fast 30-min trinnsyklus når varme-vender er `AUTO`
- **Utgang - Varme pådrag panelovn** (`input_number`, valgfri): oppdateres med panelovn-pådrag 0–100 % når varme-vender er `AUTO`
- **Rom-climate** (overordnet): hvac_mode synkroniseres med beregnet modus (heat/cool) – og settes aktivt til heat/cool om den er i «off» – når varmepumpe-vender er `AUTO`

## 8. Varsling

Debug-varsler er **av** som standard (`ix_pushover_varsling = false`). Aktiveres manuelt i innstillingene.

Hvis `Send varsel ved manuell kjøring` er aktivert, sendes det alltid Pushover når automasjonen startes manuelt. Hvis varmepumpa da er `unknown` eller `unavailable`, beskriver meldingen tydelig at varmepumpa er utilgjengelig i stedet for å vise en misvisende settpunkt-endring.

**Tittel:** `🌡️ <navn fra varmepumpe-climate> – <status/settpunkt>`

Eksempel: `🌡️ Varmepumpe (Stue) – 22°C`

**Eksempel på debug-melding (varme):**
> Pådrag: 72 % (varme) | Rom: 20,5 °C → 22 °C
> Varmepumpe: 22 °C → 24 °C (kurve 19–25 °C)
> Panelovn: 18 °C (pådrag 50 %)

**Eksempel på debug-melding (kjøling):**
> Pådrag: 65 % (kjøling) | Rom: 26 °C → 24 °C
> Varmepumpe (kjøl): 26 °C → 23 °C (invertert kurve)
> Varme: Av

## 9. Annet

### 9.1 Panelovn som supplement

Panelovnen holdes på frost-settpunkt (inaktiv) inntil:
1. Samlet pådrag er over panelovn-grensen (standard 60 %)
2. **Og** varmepumpen faktisk har rampet opp til minst 80 % av sin varmekurve

Dette sikrer at varmepumpen får tid til å «komme opp i fart» før panelovnen slås på.

**Reserve når varmepumpen er utilgjengelig (fra versjon 2026.11.00):** Er varmepumpe-climate `unknown` eller `unavailable`, kan ikke settpunktet leses (det blir 0), og varmepumpen ville aldri blitt regnet som «klar». Derfor settes `panelovn_hp_utilgjengelig_reserve` = true, `panelovn_hp_ready` blir true, og panelovnen får hele pådraget 0–100 % direkte (ikke bare delen over panelovn-grensen). Når varmepumpen kommer tilbake, gjelder vanlig logikk igjen. Bakgrunn: på et anlegg falt varmepumpens sky-styring ut, og panelovnene ble stående på 0 % selv om rommet var kaldt og pådraget var 100 %.

### 9.2 Modus-endring

Overordnet climate (rom_climate) oppdateres til beregnet modus (heat/cool) – også hvis den er i «off»-modus. Den settes aldri til «off». Trenger systemet minimalt pådrag, beholder den aktiv modus mens varmepumpen reguleres ned mot frost-settpunktet.
Dette skjer kun når `Robot varmepumpe` er PÅ (eller står i `AUTO`), og **ikke** når rom-climate har preset `none` (ingen aktiv preset). I den tilstanden beholder rom-climate den hvac-modusen brukeren selv har satt.

### 9.3 Panelovn som digital utgang (switch)

Dersom en switch-entitet er konfigurert som varme-utgang, styres den i fast 30-minutters trinnsyklus med 10-minutters slot.

- **Under 30 % pådrag:** switch av
- **30–59 % pådrag:** switch på 10 min / av 20 min (1 av 3 slot)
- **60–89 % pådrag:** switch på 20 min / av 10 min (2 av 3 slot)
- **90–100 % pådrag:** switch på hele tiden (3 av 3 slot)

Switch og climate-panelovn kan brukes **samtidig** – begge styres uavhengig med samme beregnet panelovn-pådrag.

### 9.4 Panelovn prosent-utgang (alternativ til switch)

Hvis `Utgang - Varme pådrag panelovn (input_number)` er satt, skriver automasjonen beregnet panelovn-pådrag (0–100 %) til denne entiteten.

Dette kan brukes i stedet for switch-utgangen når du ønsker egen syklustid i annen automasjon/integrasjon.
Eksempel: bruk verdien i en egen automasjon som slår et relé av/på med ønsket sykluslengde.

### 9.5 Primær og sekundær varmepumpe-entitet

Primær varmepumpe-entitet brukes alltid først. Hvis sekundær er satt, kontrollerer automasjonen 30 sekunder senere om sekundær fortsatt mangler ønsket modus, settpunkt eller vifte, og skriver endringen dit også.

Dette er nyttig når primær entitet er best til rask og lokal styring, mens sekundær kan være nyttig som reserve eller støtte andre funksjoner. I mange oppsett er primær lokal og sekundær online/cloud-basert, men automasjonen krever bare at du velger en primær og eventuelt en sekundær. Støttede funksjoner kan variere mellom entitetene, så sekundær kan noen ganger håndtere viftevalg eller andre felt som primær ikke tilbyr.

## 10. Avansert

### 10.1 Forutsettninger

- Rom-climate med pådragssignal (`power_percent`)
- Varmepumpe-climate med støtte for settpunkt-justering
- Sekundær varmepumpe-climate er valgfri, men bør peke til samme fysiske varmepumpe som primær hvis den brukes
- For kjøling: `input_select.driftsmodus_vinter_sommer` (satt av `driftsmodus_varme_kjoling_automatisk`)
- For panelovn (climate): `preset_temperatures.frost_temp` på overordnet climate (fallback: 10 °C)
- For panelovn (switch): switch-entitet tilgjengelig i HA
- For debug-varsler: Pushover-integrasjon og script `script.varsel_pushover_send_melding_webhome`

### 10.2 Eksempler

**Robot-brytere (`input_boolean`, anbefalt fra 2026.12.00):**

Én bryter per enhet. PÅ = roboten styrer enheten. AV = du styrer selv (manuell).
Bryterne kan lages i Home Assistant under Innstillinger → Enheter og tjenester → Hjelpere → Bryter, eller i en package:

```yaml
input_boolean:
  varmepumpe_stue_robot:
    name: Varmepumpe (Stue) Robot
    icon: mdi:robot

  panelovn_stue_robot:
    name: Panelovn (Stue) Robot
    icon: mdi:robot
```

Slå begge PÅ etter at de er laget (en ny bryter starter AV, som betyr manuell).

Bruk disse to entitetene i blueprint-inputene:
- `Robot varmepumpe - av/på-bryter eller AUTO/MANUELL`
- `Robot varme - av/på-bryter eller AUTO/MANUELL`

Hvis inputene ikke settes (tomt), behandles det som auto.

**Robot-knapp på dashbordet (Bubble Card sub-button):**

```yaml
sub_button:
  main:
    - entity: input_boolean.varmepumpe_stue_robot   # TILPASS
      name: Robot varmepumpe
      icon: mdi:robot
      show_name: false
      show_background: true
```

Knappen er farget når roboten er PÅ og grå når den er AV, som andre robot-knapper.

**Eldre oppsett: AUTO/MANUELL-vendere (`input_select`)** virker som før:

```yaml
input_select:
  stue_varmepumpe_stue_auto_manuell:
    name: Varmepumpe (Stue) Auto/Manuell
    options:
      - AUTO
      - MANUELL
    initial: AUTO
```

**Bytte fra velger til bryter på et anlegg:**
1. Lag de to bryterne og slå dem PÅ.
2. Bytt de to inputene i automasjonen til bryterne.
3. Bytt entitet på dashbordet.
4. Søk etter andre automasjoner som setter velgerne (f.eks. en kalenderautomasjon som setter dem tilbake til AUTO) og bytt til `input_boolean.turn_on`.
5. Slett de gamle velgerne.

Merk: Når en bryter slås PÅ igjen (eller en velger settes til AUTO), kjører roboten én gang med en gang og tar over. Deretter går den som normalt (fra 2026.12.01).

### 10.3 Relevante automasjoner og script

| Blueprint | Formål |
|---|---|
| [driftsmodus_varme_kjoling_automatisk.yaml](./blueprints/automation/driftsmodus_varme_kjoling_automatisk.yaml) | Setter `input_select.driftsmodus_vinter_sommer` som denne automasjonen leser. Se [README_automatisk_valg_varme_kjoling.md](./README_automatisk_valg_varme_kjoling.md) |
| [varsel_pushover.yaml](./blueprints/scripts/varsel_pushover.yaml) | Felles script for debug-varsler via Pushover |

### 10.4 Beregnede verdier og variabler

Kjøretid og triggere:
- Hvert **10. minutt** (`time_pattern`)
- Ved **settpunkt-endring** på rom-climate
- Ved **driftsmodus-endring** (`input_select.driftsmodus_vinter_sommer`)
- Når en **robot-bryter slås PÅ** eller en velger settes til AUTO (mal-utløser, én kjøring med en gang)
- 5 sekunder forsinkelse for å la sensorer stabilisere seg
- Ved sekundær varmepumpe-entitet: ytterligere 30 sekunder forsinket synk etter primær ved behov

**Pådragskilde (prioritert rekkefølge):**
1. `power_percent` fra rom-climate → brukes direkte (0–100 %)
2. Fallback → 50 %

**Settpunkt-kurve (varme):**
`HP-settpunkt = basis + grader_under_min + (hp_norm_power / 100) × (grader_over_maks − grader_under_min)`

**Settpunkt-kurve (kjøling, invertert):**
`HP-settpunkt = basis + grader_over_maks − (pådrag / 100) × (grader_over_maks − grader_under_min)`

**Basissettpunkt:**
`max(rom_settpunkt, comfort_settpunkt)` hvis comfort-preset finnes

**Effektive skrivegrenser for varmepumpe-settpunkt:**
- `effektiv_min = max(rapportert min_temp, manuell minimum hvis satt)`
- `effektiv_maks = min(rapportert max_temp, manuell maksimum hvis satt)`
- Tomme manuelle felt ignoreres.

**Normalisering av pådrag for varmepumpe vs. panelovn:**
- Varmepumpe (varme): pådrag 0–`panelovn_padrag_grense`% normaliseres til 0–100 % for HP-kurven
- Panelovn: pådrag fra grensen til 100 % normaliseres til 0–100 % panelovn-mål

**Kjølelogikk – oversikt:**

**Preset-basert forvalg (sjekkes alltid først):**

| Preset (rom_climate) | Resultat |
|---|---|
| `frost` | Alltid `heat` |
| `shedding` | Alltid `heat` |
| `none` | Beholder gjeldende modus. Er modus `off` → setter `heat` |
| `eco`, `comfort`, `boost` | Automatisk logikk (VINTER/SOMMER nedenfor) |

VINTER (default = heat, eco/comfort/boost):

| Tilstand | Resultat |
|---|---|
| Settpunkt < comfort-settpunkt | `heat` (kjøling sperret) |
| Romtemp > settpunkt + `inum_kjoling_vinter_varmt_grense` | `cool` (override PÅ) |
| Overordnet climate er `cool` og romtemp > settpunkt + hysterese | `cool` (override holdes) |
| Ellers | `heat` (override AV) |

SOMMER (default = cool, eco/comfort/boost):

| Tilstand | Resultat |
|---|---|
| Settpunkt < comfort-settpunkt | `heat` (kjøling sperret) |
| Romtemp < settpunkt − `inum_kjoling_sommer_kaldt_grense` | `heat` (override PÅ) |
| Overordnet climate er `heat` og romtemp < settpunkt − hysterese | `heat` (override holdes) |
| Ellers | `cool` (override AV) |

> **Eksempel VINTER** – settpunkt 21 °C, grense 2 °C, hysterese 0 °C:
> - Kjøling slår PÅ når romtemp ≥ **23 °C**
> - Kjøling slår AV når romtemp faller til **21 °C** (= settpunkt)

> **Eksempel VINTER** – settpunkt 21 °C, grense 2 °C, hysterese 0,5 °C:
> - Kjøling slår PÅ når romtemp ≥ **23 °C**
> - Kjøling slår AV når romtemp faller til **21,5 °C** (= settpunkt + hysterese)

> **Eksempel SOMMER** – settpunkt 22 °C, grense 2 °C, hysterese 0,5 °C:
> - Tvungen varme slår PÅ når romtemp ≤ **20 °C**
> - Tvungen varme slår AV når romtemp stiger til **21,5 °C** (= settpunkt − hysterese)

**Panelovn-proporsjonal-styring:**
`prop = min(1, max(0, (settpunkt − romtemp) / panelovn_delta_maks))`

Panelovn-settpunkt = `frost + (settpunkt − frost) × prop`

- prop = 0: romtemp ≥ settpunkt → frost-settpunkt (inaktiv)
- prop = 1: romtemp ≥ `panelovn_delta_maks` under settpunkt → fullt settpunkt

**Viftelogikk (krever `vifte_boost = true`):**

| Tilstand | Vifte |
|---|---|
| Preset frost | `high` |
| Pådrag ≤ 30 % | `medium` |
| Pådrag > 50 % | `high` |
| Ellers | uendret |

**Sentrale trace-variabler (synlig i HA trace-viewer):**

| Variabel | Beskrivelse |
|---|---|
| `varmepumpe_output_power` | Effektivt pådrag etter klipping til 0–100 % |
| `hp_norm_power_heat` | Normalisert HP-pådrag (0–100 %, kun varme) |
| `varmepumpe_req_spk_raw` | Råberegnet varmepumpe-settpunkt |
| `qnum_varmepumpe_req_spk` | Endelig settpunkt etter ramp og avrunding |
| `onsket_mode` | Beregnet hvac-modus (`heat`/`cool`) |
| `varmepumpe_primaer_endret` | true når primær varmepumpe fikk endret settpunkt, modus eller vifte |
| `panelovn_hp_ready_kurve` | true når varmepumpen har nådd 80 % av varmekurven |
| `panelovn_hp_utilgjengelig_reserve` | true når varmepumpen er `unknown`/`unavailable` – panelovnen tar da over |
| `panelovn_hp_ready` | true når kurven er nådd **eller** reserven er aktiv |
| `panelovn_maal_power` | Panelovn mål-pådrag (0–100 %) – brukes av både climate og switch |
| `panelovn_switch_configured` | true dersom switch-entitet er konfigurert |
| `panelovn_switch_on_slots` | Antall slot switch skal være på i 30-min syklus (0–3) |
| `panelovn_switch_slot_index` | Aktiv slot i syklusen (0,1,2) |
| `panelovn_switch_skal_aktiveres` | true dersom switch skal være på i nåværende slot |
| `panelovn_prosent_output_configured` | true dersom prosent-utgang (`input_number`) er konfigurert |
| `panelovn_prosent_output_onsket` | Beregnet prosent som skrives til valgfri prosent-utgang |
| `varmepumpe_sekundar_spk_update_needed` / `varmepumpe_sekundar_mode_update_needed` / `varmepumpe_sekundar_vifte_update_needed` | Viser hva som fortsatt må synkes til sekundær varmepumpe etter forsinkelsen |
| `drift_is_sommer` / `drift_is_vinter` | Driftsmodus-status |
| `summer_force_heat_on` / `winter_allow_cool_on` | Override-status |

### 10.5 Feilhåndtering

| Situasjon | Håndtering |
|---|---|
| `power_percent` mangler | Bruker 50 % som standardpådrag |
| `comfort_temp` mangler | Bruker rom-settpunkt direkte som basis |
| Varmepumpa støtter ikke fan-moder | Ingen vifte-oppdatering |
| `driftsmodus_vinter_sommer` ugyldig | Varmepumpa holdes i `heat`-modus |
| Settpunkt utenfor varmepumpas `[min_temp, max_temp]` | Klippes til grensene fra varmepumpas egne attributter |
| `varme_climate` ikke konfigurert | Panelovn climate-steg hoppes over |
| `varme_switch` ikke konfigurert | Panelovn switch-steg hoppes over |
| Sekundær varmepumpe ikke konfigurert | Sekundær synk-steg hoppes over |
| `preset_temperatures.frost_temp` mangler | Bruker 10 °C som fallback |
| Varme-climate utenfor `[min_temp, max_temp]` | Klippes til climate-entityens absolutte grenser |
| Overordnet climate er `off` | Overordnet oppdateres ikke; panelovn settes til frost; switch slås av |
| `panelovn_padrag_grense` er ugyldig eller ≤ 0 | hp_norm_power settes til 100 % (unngår divisjon med null) |

### 10.6 Varsling og debug info

Debug-varsler aktiveres med `ix_pushover_varsling = true`. Sendes kun ved faktisk endring.

**Meldingen inneholder:**
- Pådrag (%) og modus (kjøling/varme)
- Info om modusendring hvis aktuelt
- Romtemperatur og settpunkt
- Varmepumpe-seksjon (settpunkt nå → ønsket, pådrag med settpunkt-range)
- Varme/panelovn-seksjon (settpunkt og pådrag)
- Vifte-endring (hvis aktuelt)

Alle sentrale mellomverdier er synlige i Home Assistant **trace-viewer** for enkel feilsøking (se liste i 10.3).

## 11. Dokumentasjon

- Blueprint-beskrivelsen lenker til denne README-filen:
  https://github.com/surematu/WebHomeHelpFiles/blob/main/README_varmepumpe_regulering.md
- Når blueprinten justeres, skal denne README-filen kontrolleres og oppdateres ved behov.
- Relatert blueprint: `driftsmodus_varme_kjoling_automatisk` setter `input_select.driftsmodus_vinter_sommer`.
  Dokumentasjon: [README_automatisk_valg_varme_kjoling.md](./README_automatisk_valg_varme_kjoling.md)
