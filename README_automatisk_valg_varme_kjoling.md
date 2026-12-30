# Driftsmodus – Automatisk valg av varme- eller kjølemodus

## 1. Formål

Denne automasjonen velger automatisk driftsmodus **VINTER** eller **SOMMER** én gang per dag, basert på utetemperatur og værvarselet.

Valgt modus brukes av andre reguleringsfunksjoner (f.eks. varmepumpe-regulering) for å vite om systemet skal kjøre varme eller kjøling.

Automasjonen skal **kun** velge tillatt driftsmodus. Den regulerer ikke temperaturer, varme- eller kjøleeffekt direkte.

Valgfritt kan den også sette et **temperaturnivå** innenfor driftsmodusen: **KALDT**, **NORMAL** eller **VARMT**, og skrive en **statustekst** som sier hva som er valgt og hvorfor. Andre automasjoner kan bruke nivået, f.eks. boost på varmen når det er VINTER og KALDT. Uten de valgfrie hjelperne velges VINTER/SOMMER nøyaktig som før.

## 2. Eksempler på bruk

- **Overgangen vår→sommer:** Gjennomsnittstemperaturen siste 3 dager er over 15 °C og værmeldingen viser maks over 25 °C neste dag. Systemet bytter til SOMMER-modus og varmepumpen kan starte kjøling.
- **Tidlig høst:** Det har vært varmt, men makstemperaturen neste dag er kun 20 °C. Systemet forblir i SOMMER-modus fordi temperaturen fortsatt er over «stoppgrensen».
- **Fast vinterperiode:** Det er 15. november. Uavhengig av vær: systemet velger alltid VINTER i november–februar.
- **Ekstrem varme:** Prognosert maks er 30 °C neste dag. Systemet bytter til SOMMER selv om gjennomsnittstemperaturen er lav.
- **Kaldt i vinterferien (valgfritt temperaturnivå):** Værvarselet viser ned mot −12 °C i morgen. Nivået blir KALDT, og kalenderstyrt varme i et forsamlingslokale bruker boost i stedet for comfort. Statusen viser «VINTER · KALDT: ned mot −12 °C ons.»
- **Mild vårdag (valgfritt temperaturnivå):** Det er fortsatt VINTER, men varselet viser 17 °C med sol. Nivået blir VARMT, altså «nær sommer».

## 3. FAQ – Ofte stilte spørsmål

**Kan jeg bytte modus manuelt?**
Ja, du kan manuelt endre modus med velgeren. Velg mellom sommer og vinter. Skru av robotknappen om du ikke ønsker at automatikken neste kveld kl. 20:00 skal overskrive valget hvis beregnet modus er annerledes.

**Hva skjer om temperaturdata mangler?**
Automasjonen har fallback-logikk: bruker nåværende utetemperatur hvis historikk mangler, og kalenderperiode (faste datoer) som siste utvei. Du vil motta varsel hvis data mangler.

**Hva er fast vinterperiode og sommerperiode?**
Faste perioder er sikkerhetsgrenser: november–februar er alltid VINTER, juni–august er alltid riktig modus basert på beregninger. Disse kan endres i innstillingene.

**Hva er «soltillegg»?**
På dager med lite skyer er sola varmere og den faktiske temperaturen høyere. Soltillegget legger til noen grader på prognosert maksimumstemperatur basert på skydekning – for å gi en mer realistisk vurdering.

**Hvordan beregnes skydekket?**
Automasjonen henter timeprognosen fra værvarsel-entiteten og leser skydekning (cloud_coverage) for timene kl. 10–18 neste dag. Gjennomsnittet av disse verdiene brukes som grunnlag for soltillegget. Er skydekning-data ikke tilgjengelig for noen timer, utelates disse. Dersom ingen timer finnes, settes soltillegget til 0 °C.

**Hva er «hysterese»?**
Hysterese er en buffer som hindrer systemet i å hoppe frem og tilbake mellom VINTER og SOMMER ved grenseverdier. Systemet forblir i SOMMER-modus selv om temperaturen faller litt under «stoppgrensen».

**Når får jeg varsel?**
Når VINTER/SOMMER byttes, når temperaturnivået endres, når du kjører automasjonen manuelt, og når data mangler. Er alt som før kl. 20:00, kommer det ikke noe varsel. Se §8.1.

**Hva er temperaturnivå?**
Et ekstra valg ved siden av VINTER/SOMMER som sier om været er ekstremt for årstiden. Det er alltid relativt til driftsmodusen:

| Driftsmodus | KALDT | NORMAL | VARMT |
|---|---|---|---|
| VINTER | Svært kaldt (standard: laveste under −5 °C) | Vanlig vinter | Mildt, nær sommer (standard: høyeste inkl. sol over 10 °C) |
| SOMMER | Kjølig, nær vinter (standard: laveste under 8 °C) | Vanlig sommer | Svært varmt (standard: høyeste inkl. sol over 28 °C) |

**Må jeg bruke temperaturnivå?**
Nei. Det brukes bare hvis hjelperen `input_select.driftsmodus_temperatur` finnes. Uten den er alt som før.

**Endrer temperaturnivå VINTER/SOMMER?**
Nei. VINTER/SOMMER velges akkurat som før, og automasjoner som bruker driftsmodusen merker ingen forskjell.

**Hvorfor hopper ikke nivået fram og tilbake rundt grensen?**
Når nivået først er KALDT eller VARMT, må temperaturen gå 2 °C tilbake forbi grensen før det blir NORMAL igjen (hysterese, kan endres).

**Kan jeg sette temperaturnivå selv?**
Ja, men automatikken setter det på nytt neste kveld kl. 20:00.

## 4. Hva slags info trengs

- En **vær-entitet** i Home Assistant som støtter prognose (f.eks. yr.no)
- En **`input_select`-entitet** med valgene VINTER og SOMMER (standard: `input_select.driftsmodus_vinter_sommer`)
- Følgende entiteter er **hardkodet** og må eksistere i Home Assistant:
  - `sensor.utetemperatur` – nåværende utetemperatur
  - `sensor.utetemperatur_snitt_72_timer` – gjennomsnittstemperatur siste 72 timer (se eksempel i avansert seksjon)
- **Valgfritt** – brukes bare hvis de finnes (ferdig oppsett i [packages/driftsmodus_hjelpere.yaml](./packages/driftsmodus_hjelpere.yaml)):

| Type hjelper | Navn | Entitet | Innstillinger |
|---|---|---|---|
| Nedtrekksliste (input_select) | Driftsmodus - Temperatur | `input_select.driftsmodus_temperatur` | Valgene `NORMAL`, `KALDT`, `VARMT`, med NORMAL **først** (en ny hjelper starter på første valg) |
| Tekst (input_text) | Driftsmodus - Status | `input_text.driftsmodus_status` | Maks lengde 255 |
| Tekst (input_text) | Driftsmodus - Status - Utvidet forklaring | `input_text.driftsmodus_forklaring` | Maks lengde 255 |

Statustekstene kan brukes uten temperaturnivå, og omvendt.

Packagen lager også fem sensorer med tallene som avgjorde, til grafer og stegstolpe på dashbordet: `sensor.driftsmodus_prognose_min`, `sensor.driftsmodus_prognose_maks_med_sol`, `sensor.driftsmodus_grense_kaldt`, `sensor.driftsmodus_grense_varmt` og `sensor.driftsmodus_grense_sommer` (grensen for å starte sommer, med stoppgrensen, snittgrensen og den faste vinterperioden som attributter). De fylles fra hendelsen automasjonen sender (se §6.3), så de trenger ikke lages for hånd.

## 5. Innstillinger

**Kalenderperioder:**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Fast vinterperiode start | 1. november | Fra denne datoen: alltid VINTER |
| Fast vinterperiode slutt | 1. mars | Til denne datoen: alltid VINTER |
| Fast sommerperiode start | 1. juni | Start av sommerperioden |
| Fast sommerperiode slutt | 31. august | Slutt av sommerperioden |

**Terskler og soltillegg:**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Sommergrense – snitt 72 timer | 15 °C | Snitttemperatur over denne → kan bytte til SOMMER |
| Start kjøling – maks neste dag inkl. soltillegg | 24 °C | Skift til SOMMER når maks er over denne |
| Stopp kjøling – maks neste dag inkl. soltillegg | 21 °C | Behold SOMMER mens maks er over denne (hysterese) |
| Ekstrem varme – prognosert maks neste dag | 26 °C | Bytt til SOMMER uavhengig av snitttemperatur |
| Soltillegg ved 0–30 % skydekning | 3 °C | Legges til prognosert maks ved klart vær |
| Soltillegg ved 31–60 % skydekning | 2 °C | Legges til ved litt skydekke |
| Soltillegg ved 61–85 % skydekning | 1 °C | Legges til ved mye skydekke |
| Soltillegg ved 86–100 % skydekning | 0 °C | Ingen tillegg ved overskyet |

**Temperaturnivå (Valgfri):** brukes bare hvis `input_select.driftsmodus_temperatur` finnes.

| Innstilling | Standard | Forklaring |
|---|---:|---|
| VINTER – kaldt | −5 °C | KALDT når laveste temperatur neste døgn er under denne |
| VINTER – varmt (nær sommer) | 10 °C | VARMT når høyeste temperatur neste døgn inkl. soltillegg er over denne |
| SOMMER – kaldt (nær vinter) | 8 °C | KALDT når laveste temperatur neste døgn er under denne |
| SOMMER – varmt | 28 °C | VARMT når høyeste temperatur neste døgn inkl. soltillegg er over denne |
| Hysterese temperaturnivå | 2 °C | Hvor langt temperaturen må gå tilbake forbi grensen før nivået blir NORMAL igjen |

**Varsling (Valgfri):**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Pushover destination | pushover | Mottakergruppe. La stå tomt for å deaktivere varsling |
| Pushover prioritet | 0 | Prioritet for varselet |
| Pushover TTL (sekunder) | 604800 | Levetid for varselet |
| Send varsel ved manuell kjøring | true | Sett til av for å ikke varsle ved manuell kjøring |
| Vis ekstra begrunnelse | false | Legger den detaljerte begrunnelsen (✅/❌ per regel) nederst i varselet |

**Avansert:**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Kjør automatisk kl. 20:00 | true | Sett til av for å deaktivere automatisk kjøring |

## 6. Funksjonsbeskrivelse

Automasjonen kjøres automatisk kl. 20:00 hver kveld og sjekker følgende regler i rekkefølge (stopper ved første treff):

1. **Fast vinterperiode:** Er datoen i vinterperioden? → VINTER
2. **Etablert varmt vær:** Snitt 72t over sommergrense **og** prognosert maks inkl. soltillegg over startgrense → SOMMER
3. **Ekstrem varme:** Prognosert maks over ekstremgrense → SOMMER
4. **Behold SOMMER (hysterese):** Allerede i SOMMER **og** prognosert maks inkl. soltillegg over stoppgrense → behold SOMMER
5. **Behold SOMMER uten prognose:** Allerede i SOMMER, prognose mangler, men snitt 72t er over sommergrense → behold SOMMER
6. **Reserve ved manglende data:** Bruk fast periode eller behold gjeldende modus
7. **Fallback:** VINTER

Beregnet modus sammenlignes med gjeldende modus:
- Ved endring: oppdater modus og send varsel
- Ved lik modus: ingen endring (varsel sendes kun om det er vesentlig datamangel, eller ved manuell kjøring)

### 6.1 Temperaturnivå (valgfritt)

Kjøres etter at VINTER/SOMMER er satt, og bare hvis `input_select.driftsmodus_temperatur` finnes.

1. **Grenser:** grensene for den driftsmodusen som nettopp ble valgt, brukes (VINTER eller SOMMER).
2. **Kaldt:** laveste temperatur i værvarselet for i morgen er under grensen for kaldt.
3. **Varmt:** høyeste temperatur i morgen, inkl. soltillegg, er over grensen for varmt.
4. **Hysterese:** er nivået allerede KALDT, holdes det så lenge laveste temperatur er under grensen + hysterese. Det samme gjelder motsatt for VARMT. Byttet driftsmodus i samme kjøring, brukes ikke hysterese.
5. **Resultat:** KALDT, VARMT eller NORMAL. Er både kaldt og varmt sant samtidig (f.eks. varm dag og kald natt), vinner den enden som hører til årstiden: kaldt i VINTER, varmt i SOMMER. Den andre enden ses fortsatt i tallene i den utvidede forklaringen. Mangler værvarselet, blir nivået NORMAL.
6. Hjelperen oppdateres bare når nivået endres.

### 6.2 Statustekster (valgfritt)

Skrives ved hver kjøring hvis hjelperne finnes. Historikken i Home Assistant viser når teksten endret seg.

- **Status (hovedstatus, kort):** hva som er valgt og hvorfor. Når nivået er NORMAL (eller ikke brukes), er «hvorfor» årsaken til driftsmodusen. Ellers er det temperaturen som ga nivået.
- **Utvidet forklaring:** enkel tekst som ikke gjentar hovedstatusen: temperaturene for dagen værvarselet gjelder, og grensen som gjelder. Når teksten ble skrevet, ser du i historikken. Detaljene (regel, soltillegg, snitt 72 t) står i Pushover-begrunnelsen og i trace.

Tekstene bruker ukedagen værvarselet gjelder for (man, tir, ons …), ikke «i morgen». De står til neste kjøring, og «i morgen» ville da vært feil dagen etter.

| Situasjon | Status (kort) | Utvidet forklaring |
|---|---|---|
| Vanlig vinter | VINTER · NORMAL: vintermåned (jan). | Ons mellom −3 og 1 °C. Normalt nivå er mellom −5 og 10 °C. |
| Kaldt i vinterperioden | VINTER · KALDT: ned mot −12,4 °C ons. | Vintermåned (jan). Ons mellom −12,4 og −6 °C. Kaldt er under −5 °C. |
| Kaldt holdes (hysterese) | VINTER · KALDT: ned mot −4 °C fre (holdes til over −3 °C). | Vintermåned (jan). Fre mellom −4 og 0,5 °C. Kaldt er under −5 °C. |
| Mild vinterdag | VINTER · NORMAL: vintermåned (feb). | Ons mellom 2 og 9 °C. Normalt nivå er mellom −5 og 10 °C. |
| Kald vår | VINTER · NORMAL: ikke varmt nok for sommerdrift. | Ons mellom 2 og 9 °C. Normalt nivå er mellom −5 og 10 °C. |
| Mild vår, nær sommer | VINTER · VARMT: opp mot 17 °C ons (med sol). | Ikke varmt nok for sommerdrift. Ons mellom 6 og 14 °C. Varmt er over 10 °C. |
| Sommer starter | SOMMER · NORMAL: varmt vær over tid. | Ons mellom 11 og 23 °C. Normalt nivå er mellom 8 og 28 °C. |
| Vanlig sommer | SOMMER · NORMAL: fortsatt varmt nok for sommerdrift. | Ons mellom 13 og 21 °C. Normalt nivå er mellom 8 og 28 °C. |
| Hetebølge | SOMMER · VARMT: opp mot 30,4 °C ons (med sol). | Fortsatt varmt nok for sommerdrift. Ons mellom 17 og 27,4 °C. Varmt er over 28 °C. |
| Kjølig sommernatt | SOMMER · KALDT: ned mot 6,5 °C ons. | Fortsatt varmt nok for sommerdrift. Ons mellom 6,5 og 20 °C. Kaldt er under 8 °C. |
| Meldt ekstrem varme | SOMMER · VARMT: opp mot 29 °C ons (med sol). | Meldt svært varmt ons. Ons mellom 16 og 27 °C. Varmt er over 28 °C. |
| Høst, tilbake til vinter | VINTER · NORMAL: ikke varmt nok for sommerdrift. | Ons mellom 4 og 9 °C. Normalt nivå er mellom −5 og 10 °C. |
| Værvarselet mangler | VINTER · NORMAL: vintermåned (jan). Værvarselet mangler. | Fant ikke værvarselet for ons. Normalt nivå er mellom −5 og 10 °C. |
| Temperaturdata mangler | VINTER · NORMAL: temperaturdata mangler, vintermåned (jan). | Ons mellom −3 og 1 °C. Normalt nivå er mellom −5 og 10 °C. |
| Uten temperaturnivå-hjelper | VINTER: vintermåned (jan). | Ons mellom −12,4 og −6 °C. |
| Varm dag, kald natt (sommer) | SOMMER · VARMT: opp mot 30 °C ons (med sol). | Fortsatt varmt nok for sommerdrift. Ons mellom 6 og 27 °C. Varmt er over 28 °C. |
| Kald natt, mild dag (vinter) | VINTER · KALDT: ned mot −6 °C ons. | Ikke varmt nok for sommerdrift. Ons mellom −6 og 13 °C. Kaldt er under −5 °C. |

Korte årsaker per regel: 1 vintermåned (<måned>), f.eks. «vintermåned (jan)», 2 varmt vær over tid, 3 meldt svært varmt <ukedag>, 4 fortsatt varmt nok for sommerdrift, 5 varmt over tid (hovedstatusen sier i tillegg at værvarselet mangler), 6 temperaturdata mangler + vintermåned (<måned>), sommermåned (<måned>) eller beholder modus, 7 ikke varmt nok for sommerdrift.

### 6.3 Hendelse med alle verdier

Til slutt i hver kjøring sendes hendelsen `webhome_driftsmodus_update` med alle tallene og tekstene, på samme måte som snøsmelt sender `webhome_snosmelt_update`. Sensorene i packagen fanger den opp. Flere sensorer kan legges til i packagen uten å endre automasjonen. Innholdet står i §10.4.

## 7. Resultat

- **`input_select.driftsmodus_vinter_sommer`** (eller valgt entitet) settes til VINTER eller SOMMER
- **`input_select.driftsmodus_temperatur`** (valgfri) settes til KALDT, NORMAL eller VARMT
- **`input_text.driftsmodus_status`** og **`input_text.driftsmodus_forklaring`** (valgfrie) får statustekst ved hver kjøring
- Hendelsen **`webhome_driftsmodus_update`** sendes ved hver kjøring. Med packagen blir den til sensorene `sensor.driftsmodus_prognose_min`, `sensor.driftsmodus_prognose_maks_med_sol`, `sensor.driftsmodus_grense_kaldt`, `sensor.driftsmodus_grense_varmt` (ukjent når værvarselet mangler) og `sensor.driftsmodus_grense_sommer`

## 8. Varsling

Varsling er aktivert som standard (pushover destination er satt til `pushover`). Varselet er kort og sier det samme som statusen på dashbordet: hva som er endret, hva som gjelder nå, og temperaturene som avgjorde.

### 8.1 Når sendes varsel?

Automasjonen kjører hver kveld kl. 20:00. Varsel sendes **bare** i disse tilfellene:

| Når | Tittel | Første linje |
|---|---|---|
| VINTER/SOMMER byttes | 🔥 Driftsmodus VINTER (eller ❄️ … SOMMER) | Byttet fra SOMMER til VINTER. |
| Temperaturnivået endres (KALDT/NORMAL/VARMT, krever hjelperen) | 🔥 Driftsmodus VINTER · KALDT | Temperaturnivå endret fra NORMAL til KALDT. |
| Du kjører automasjonen manuelt («Send varsel ved manuell kjøring» på) | Som over | Ingen endring (kjørt manuelt). |
| Ingen endring, men værvarsel eller temperaturdata mangler | ℹ️ Driftsmodus uendret - manglende data | Ingen endring. |
| Hjelperne er satt opp feil | ⚠️ Feil – Driftsmodus … | Hva som er feil |

Er alt som før kl. 20:00, sendes ingenting.

### 8.2 Eksempler

**Temperaturnivået endres:**
> **🔥 Driftsmodus VINTER · KALDT**
> Temperaturnivå endret fra NORMAL til KALDT.
> Ned mot −8 °C søn.
> Vintermåned (des). Søn mellom −8 og −5,5 °C. Kaldt er under −5 °C.

**Bytte til sommer:**
> **❄️ Driftsmodus SOMMER · NORMAL**
> Byttet fra VINTER til SOMMER.
> Varmt vær over tid.
> Ons mellom 11 og 23 °C. Normalt nivå er mellom 8 og 28 °C.

**Bytte til vinter og nytt nivå samtidig:**
> **🔥 Driftsmodus VINTER · KALDT**
> Byttet fra SOMMER til VINTER, og temperaturnivå fra VARMT til KALDT.
> Ned mot −6 °C ons.
> Ikke varmt nok for sommerdrift. Ons mellom −6 og 8 °C. Kaldt er under −5 °C.

**Manuell kjøring:**
> **🔥 Driftsmodus VINTER · NORMAL**
> Ingen endring (kjørt manuelt).
> Vintermåned (jan).
> Ons mellom −3 og 1 °C. Normalt nivå er mellom −5 og 10 °C.

**Værvarselet mangler:**
> **ℹ️ Driftsmodus uendret - manglende data**
> Ingen endring.
> Vintermåned (jan). Værvarselet mangler.
> Fant ikke værvarselet for ons. Normalt nivå er mellom −5 og 10 °C.

**Uten hjelperen for temperaturnivå:**
> **🔥 Driftsmodus VINTER**
> Byttet fra SOMMER til VINTER.
> Ikke varmt nok for sommerdrift.
> Ons mellom 7 og 13 °C.

### 8.3 Ekstra begrunnelse

Slår du på «Vis ekstra begrunnelse» (av som standard), kommer den detaljerte begrunnelsen nederst: ✅/❌ for hver regel, grensene for temperaturnivå, og hvilke data som mangler. ✅ betyr at betingelsen er oppfylt, ❌ at den ikke er det.

> Begrunnelse 1 ✅:
> -✅ Dato (12/12) er innenfor fast vinterperiode (1/11–1/3).
>
> Match på regel 1.
>
> Begrunnelse temperaturnivå KALDT:
> -✅ Laveste temperatur i morgen (-8) under grense for kaldt (-5).
> -❌ Høyeste temperatur inkl. soltillegg (-4.5) over grense for varmt (10).

## 9. Annet

### 9.1 Virkning av valgt modus

Modus-valget brukes av andre automasjoner (f.eks. varmepumpe-regulering) for å avgjøre om varme eller kjøling er tillatt:

**VINTER:**
- Tillat varmedrift (varmepumpe og panelovner)
- Sperr kjøledrift

**SOMMER:**
- Tillat kjøledrift
- Sperr varmedrift og elektriske varmeovner

### 9.2 Bruke temperaturnivå i andre automasjoner

Sjekk alltid både driftsmodus og nivå, og sjekk bare for nivået du vil reagere på (aldri for NORMAL). Da virker automasjonen også på anlegg som ikke har hjelperen, og en rar kombinasjon satt for hånd gjør ingenting.

```yaml
variables:
  # boost i VINTER når det er KALDT, ellers comfort
  varme_preset: >-
    {{ 'boost'
       if is_state('input_select.driftsmodus_vinter_sommer', 'VINTER')
          and is_state('input_select.driftsmodus_temperatur', 'KALDT')
       else 'comfort' }}
```

### 9.3 Statusboks på dashbordet

Viser hovedstatusen med den utvidede forklaringen under, laget med standardkortene i Home Assistant: blå ved KALDT, oransje ved VARMT, ellers grønn.

```yaml
- type: markdown
  content: >-
    {% set status = states('input_text.driftsmodus_status') %}
    {% set forklaring = states('input_text.driftsmodus_forklaring') %}
    {% set niva = states('input_select.driftsmodus_temperatur') %}
    {% set type = 'info' if niva == 'KALDT' else ('warning' if niva == 'VARMT' else 'success') %}
    <ha-alert alert-type="{{ type }}" title="Driftsmodus">{{ status }}<br><br><small>{{ forklaring }}</small></ha-alert>
```

Historikken for `input_text.driftsmodus_status` viser når status endret seg, hva som ble valgt og hvorfor.

**Samlet kort med temperaturskala:** [dashboards/driftsmodus_dashbord_eksempel.yaml](./dashboards/driftsmodus_dashbord_eksempel.yaml) har et ferdig kort (button-card) med status øverst og en skala under som viser Kaldt, Normal og Varmt, temperaturene neste døgn og når sommer er mulig. Samme fil har en Bubble Card-boble med nedtrekkslister for VINTER/SOMMER og KALDT/NORMAL/VARMT og robot-knapp for automasjonen. Kortene krever hjelperne i packagen.

## 10. Avansert

### 10.1 Forutsettninger

- **`sensor.utetemperatur`** – nåværende utetemperatur (hardkodet)
- **`sensor.utetemperatur_snitt_72_timer`** – 72-timers snitt (hardkodet)
- **`input_select.driftsmodus_vinter_sommer`** – entitet med valgene VINTER og SOMMER
- Vær-entitet som støtter `weather.get_forecasts` (hourly)
- Pushover-integrasjon og script `script.varsel_pushover_send_melding_webhome`
- Valgfritt (hardkodet): `input_select.driftsmodus_temperatur` (valgene NORMAL, KALDT, VARMT), `input_text.driftsmodus_status` og `input_text.driftsmodus_forklaring`. Ferdig package: [packages/driftsmodus_hjelpere.yaml](./packages/driftsmodus_hjelpere.yaml)

### 10.2 Eksempler

**`sensor.utetemperatur_snitt_72_timer` (legg i `configuration.yaml`):**
```yaml
sensor:
  - platform: statistics
    name: utetemperatur_snitt_72_timer
    entity_id: sensor.utetemperatur
    state_characteristic: average_step
    max_age:
      hours: 72
```

**Egen sensor fra hendelsen** (packagen har fem ferdige; legg til flere på samme måte):
```yaml
template:
  - trigger:
      - trigger: event
        event_type: webhome_driftsmodus_update
    sensor:
      - name: Driftsmodus - Snitt 72 timer brukt
        unique_id: driftsmodus_snitt_72_brukt
        device_class: temperature
        unit_of_measurement: "°C"
        state: "{{ trigger.event.data.avg_72h | float(none) }}"
```

**Valgfrie hjelpere for temperaturnivå, status og sensorer:** kopier [packages/driftsmodus_hjelpere.yaml](./packages/driftsmodus_hjelpere.yaml) til `/config/packages/`, start Home Assistant på nytt, og kjør automasjonen manuelt én gang.

### 10.3 Relevante automasjoner og script

| Blueprint | Formål |
|---|---|
| [varmepumpe_regulering.yaml](./blueprints/automation/varmepumpe_regulering.yaml) | Bruker `input_select.driftsmodus_vinter_sommer` for å avgjøre varme/kjøling. Se [README_varmepumpe_regulering.md](./README_varmepumpe_regulering.md) |
| [varsel_pushover.yaml](./blueprints/scripts/varsel_pushover.yaml) | Felles script for Pushover-utsending |

### 10.4 Beregnede verdier og variabler

| Variabel | Beskrivelse |
|---|---|
| Gjennomsnittstemperatur 72t | Lest fra `sensor.utetemperatur_snitt_72_timer` |
| Nåtemperatur | Lest fra `sensor.utetemperatur` (fallback hvis historikk mangler) |
| Soltillegg | Beregnet fra gjennomsnittlig skydekning kl. 10–18 neste dag (timeprognose). |
| Maks inkl. soltillegg | Prognosert maks neste dag + soltillegg |
| Utløsende regel | Regel 1–7 som ga det endelige modus-valget |
| `forecast_min_next_day` | Laveste temperatur i timevarselet for i morgen (grunnlag for kaldt) |
| `level_entity_exists` / `level_entity_valid` | Finnes hjelperen for temperaturnivå, og har den de tre valgene |
| `level_cold_limit` / `level_warm_limit` | Grensene for valgt driftsmodus (VINTER eller SOMMER) |
| `level_cold_release` / `level_warm_release` | Grensene for å gå tilbake til NORMAL (grense ± hysterese) |
| `level_cold_start` / `level_cold_keep` | Kaldt fordi under grensen / holdes av hysterese (tilsvarende for varmt) |
| `calculated_level` / `level_changed` | Beregnet nivå, og om det skiller seg fra hjelperen |
| `status_day` | Ukedagen værvarselet gjelder for (man, tir, ons …), brukt i statustekstene |
| `status_main_text` / `status_explanation_text` | Tekstene som skrives til statushjelperne |

Hendelsen `webhome_driftsmodus_update` inneholder: `mode_entity`, `mode`, `mode_before`, `mode_changed`, `rule`, `level_active`, `level`, `level_before`, `level_changed`, `level_kept_by_hysteresis`, `status`, `explanation`, `forecast_available`, `forecast_day`, `temp_min`, `temp_max`, `temp_max_sol`, `solar_addition`, `cloud_avg_10_18`, `avg_72h`, `avg_72h_source`, `limit_cold`, `limit_warm`, `limit_cold_release`, `limit_warm_release`, `limit_summer_avg`, `limit_start_cooling`, `limit_stop_cooling`, `limit_extreme_heat`, `manual_run`, `winter_start_month`, `winter_start_day`, `winter_end_month`, `winter_end_day`, `in_winter_period`. Grensene for kaldt/varmt er de som gjelder for valgt driftsmodus. `level` er tom når hjelperen for temperaturnivå ikke finnes. `winter_*` er den faste vinterperioden fra innstillingene, og `in_winter_period` sier om dagens dato er innenfor den (da er SOMMER ikke mulig).

### 10.5 Feilhåndtering

| Situasjon | Håndtering |
|---|---|
| Driftsmodus-entitet mangler VINTER/SOMMER | Feilvarsel sendes, kjøring avbrytes |
| `sensor.utetemperatur_snitt_72_timer` utilgjengelig | Bruker `sensor.utetemperatur` som fallback |
| Begge temperaturkilder mangler | Kalenderperiode brukes som reserve |
| Temperaturprognose mangler | Prognose-regler hoppes over |
| Skydekning mangler | Soltillegg = 0 °C |
| `sensor.utetemperatur` utilgjengelig | Alltid varsel uavhengig av om historikk kompenserte |
| `input_select.driftsmodus_temperatur` finnes ikke | Temperaturnivå hoppes over uten varsel. Alt annet som før |
| `input_select.driftsmodus_temperatur` mangler ett av valgene | Varsel «⚠️ Feil – Driftsmodus temperaturnivå» hver kjøring. Nivået oppdateres ikke, driftsmodus settes som vanlig |
| Værvarselet mangler | Temperaturnivå blir NORMAL |
| Statushjelperne finnes ikke | Hoppes over hver for seg |
| Skriving til de valgfrie hjelperne feiler | Fortsetter (`continue_on_error`). Driftsmodus er allerede satt |

### 10.6 Varsling og debug info

- Alle sentrale mellomverdier er synlige i Home Assistant trace-viewer (stegvise variabler)
- Inkluderer: beregnet modus, utløsende regel, snitt 72t, nå-temp, prognose maks, skydekning, soltillegg, datatilgjengelighet
- Temperaturnivå og status ligger i Steg 22a–22i i trace, etter at driftsmodus er skrevet (Steg 22). Hendelsen sendes i Steg 22j
- «Vis ekstra begrunnelse» (av som standard) legger den detaljerte begrunnelsen nederst i varselet. Varselteksten bygges i Steg 22k

## 11. Dokumentasjon

- Blueprint-beskrivelsen lenker til denne README-filen:
  https://github.com/surematu/WebHomeHelpFiles/blob/main/README_automatisk_valg_varme_kjoling.md
- Når blueprinten justeres, skal denne README-filen kontrolleres og oppdateres ved behov.
