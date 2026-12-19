# Temperaturalarm – automatisk varsel ved høy temperatur eller sensor-feil

## 1. Formål

Sender varsel via Pushover når en temperatursensor overstiger én av to grenseverdier i en bestemt tid, eller når sensoren slutter å rapportere.

Den kan også minne om feilen onsdager kl. 09:00 så lenge den står.

Typisk bruksområde er overvåkning av frysere, kjølerom, serverrom eller andre steder hvor temperaturavvik bør fanges opp raskt.

## 2. Eksempler på bruk

- **Fryserboks:** Sett terskel 1 til −5 °C. Får du varsel vet du at fryseren har steget for høyt og maten kan stå i fare.
- **Serverrom:** Sett terskel 1 til 30 °C og terskel 2 til 35 °C. Rask varsling ved overoppheting.
- **Kjøleskap på hytta:** Brukes til å oppdage at kjøleskapet har sluttet å kjøle under fravær.
- **Defekt sensor:** Varsler automatisk om en temperatursensor slutter å sende data.

## 3. FAQ – Ofte stilte spørsmål

**Hva er forskjellen på terskel 1 og terskel 2?**
Terskel 1 utløser varsel etter 15 minutter over grensen. Terskel 2 brukes gjerne til et enda høyere (mer alvorlig) nivå, og venter 60 minutter. Du kan bruke begge for ulike alvorlighetsgrader.

**Kan jeg stille inn andre verdier enn standardverdiene?**
Ja, alle terskler stilles inn i innstillingene når du oppretter automasjonen.

**Hva skjer om sensoren ikke rapporterer lenger?**
Når sensoren har vært «ukjent» eller «utilgjengelig» i 15 minutter, sender automasjonen et eget varsel om det.

**Hva om fryseren alt er for varm når Home Assistant starter, for eksempel etter et strømbrudd?**
Da kommer varselet innen en halvtime (terskel 1) eller to timer (terskel 2). Det krever at «Feil siden» er valgt.

**Kan jeg bruke ett varselnavn som er enklere å forstå enn sensor-ID-en?**
Ja, du kan sette et egendefinert navn som vises i varselet i stedet for det tekniske sensornavnet.

**Varsler automasjonen kontinuerlig om temperaturen fortsatt er for høy?**
Den varsler ved selve overgangen (når temperaturen har vært for høy lenge nok). Velger du en hjelper som «Feil siden», får du i tillegg en påminnelse onsdager kl. 09:00 når feilen har stått i 72 timer eller mer.

**Er én påminnelse i uka nok for en fryser?**
Maten kan være ødelagt lenge før det. Vil du ha den oftere, velg alle ukedager og sett «Feilen må ha stått i» til 24 timer.

## 4. Hva slags info trengs

- En temperatursensor i Home Assistant (f.eks. sensor for fryser, serverrom)
- Grenseverdier (°C) du vil varsles om ved overskridelse
- Pushover-integrasjonen må være satt opp og scriptet `script.varsel_pushover_send_melding_webhome` være installert

## 5. Innstillinger

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Temperatursensor | – | Sensoren som overvåkes |
| Egendefinert sensornavn | (tomt) | Valgfritt navn som vises i varselet. Bruker sensornavnet hvis tomt. |
| Terskel 1 (°C) | −5 | Temperatur over denne verdien i 15 minutter utløser varsel |
| Terskel 2 (°C) | −15 | Temperatur over denne verdien i 60 minutter utløser varsel |
| Pushover destination | pushover | Mottakergruppe for varselet |
| Pushover prioritet | 0 | Prioritet for varselet (−2 = lavest, 2 = høyest) |
| Levetid varsel (timer) | 168 | Hvor lenge varselet er synlig (168 = 7 dager). Er «Feil siden» valgt, er varselet i stedet synlig til neste påminnelse kan komme |

**Påminnelse (valgfri):**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Feil siden | (tomt) | Dato og klokke-hjelper (`input_datetime` med dato og klokkeslett), én per sensor. Tom = ingen påminnelse. **Sett den til 01.01.2000 kl. 00:00 når den er ny**, for en ny hjelper starter på «i dag» |
| Ukedag(er) for påminnelse | Onsdag | |
| Klokkeslett for påminnelse | 09:00 | |
| Feilen må ha stått i (timer) | 72 | Nyere feil påminnes ikke |

> **Merk om standardverdiene:** Standard terskel 1 er −5 °C og terskel 2 er −15 °C – disse er tilpasset fryserboks-overvåkning. Juster til aktuelt bruksområde.

## 6. Funksjonsbeskrivelse

Automasjonen overvåker én temperatursensor hele tiden:

1. **Terskel 1:** Temperaturen stiger over terskel 1 og holder seg der i minst 15 minutter → varsel sendes.
2. **Terskel 2:** Temperaturen stiger over terskel 2 og holder seg der i minst 60 minutter → varsel sendes.
3. **Sensoren svarer ikke:** Sensoren er «ukjent» eller «utilgjengelig» i minst 15 minutter → varsel sendes.
4. **Påminnelse:** På valgt ukedag og klokkeslett sendes en påminnelse når feilen fortsatt står og har stått lenge nok.
5. **I orden igjen:** Temperaturen er under begge grensene i 15 minutter → «Feil siden» nullstilles. Det sendes ikke varsel.
6. **Sikkerhetsnett:** Hvert kvarter sjekkes det om det står en feil som ikke er varslet, for eksempel fordi det alt var for varmt da Home Assistant startet. Holder feilen seg like lenge som over, sendes varselet. Det samme nettet nullstiller «Feil siden» hvis temperaturen kom i orden mens Home Assistant var av. Krever at «Feil siden» er valgt.

Når en trigger utløses, bestemmes sensornavnet (egendefinert → friendly_name → entity_id) og et Pushover-varsel sendes.

## 7. Resultat

Resultatet er et Pushover-varsel til valgt mottakergruppe. Er «Feil siden» valgt, skrives tidspunktet feilen begynte dit. 01.01.2000 betyr «ingen feil».

## 8. Varsling

Varsling er aktiv som standard (pushover destination er satt til `pushover`).

**Tittel:** Sensornavnet (egendefinert navn, eller sensorens friendly_name / entity_id)

**Melding ved terskel 1 (15 min):**
> Temp over −5 °C for 15m.

**Melding ved terskel 2 (60 min):**
> Temp over −15 °C for 60m.

**Melding når sensoren ikke svarer (15 min):**
> Sensoren har ikke svart på 15 minutter, så temperaturen er ukjent.

Med «Feil siden» valgt står det også: «Neste påminnelse: onsdag 13.1. kl. 09:00 hvis feilen står.»

**Påminnelse:**
> 🧊 Fryseskap 🧊 (påminnelse)
> Temperaturen er fortsatt for høy: -2,9 °C (grense -5 °C). Feilen har stått siden 04.01. kl. 10:01 (8d 22h).
>
> Neste påminnelse: onsdag 20.1. kl. 09:00 hvis feilen står.

## 9. Annet

Påminnelsen følger samme regel som snøsmelt, tappevann, utelys og enhetsvarselet, så alt kommer samtidig.

## 10. Avansert

### 10.1 Forutsettninger

- Pushover-integrasjonen må være konfigurert i Home Assistant.
- Script-blueprintet `varsel_pushover.yaml` (script `script.varsel_pushover_send_melding_webhome`) må være installert.

### 10.2 Eksempler

```yaml
alias: Fryseskap - Temperaturalarm
use_blueprint:
  path: surematu/temperature_sensor_alarm.yaml
  input:
    temp_sensor: sensor.fryseskap_temperatur
    custom_sensor_name: Fryseskap
    fault_since: input_datetime.fryseskap_temperaturfeil_siden   # valgfri, gir påminnelse
```

### 10.3 Relevante automasjoner og script

| Blueprint | Formål |
|---|---|
| [varsel_pushover.yaml](./blueprints/scripts/varsel_pushover.yaml) | Felles script for å sende Pushover-varsler. Brukes av denne automasjonen for utsending. |

### 10.4 Beregnede verdier og variabler

| Variabel | Beskrivelse |
|---|---|
| `sensor_name` | Sensornavnet som vises i varselet. Bruker egendefinert navn → friendly_name → entity_id |
| `fault_now` | Om temperaturen er for høy eller ukjent akkurat nå |
| `net_kind` | Hva sikkerhetsnettet fant: `unknown`, `alarm_1`, `alarm_2` eller `ok` |
| `alarm_kind` | Hvilket varsel som sendes: `alarm_1`, `alarm_2`, `unknown` eller tom |
| `same_fault` | Sensoren byttet mellom «ukjent» og «utilgjengelig». Det er samme feil og varsles ikke på nytt |
| `fault_ts`, `age_h` | Når feilen begynte, og hvor lenge den har stått |
| `next_reminder_ts`, `alert_ttl_hours` | Når neste påminnelse kan komme, og hvor lenge varselet er synlig |

### 10.5 Feilhåndtering

Påminnelsen sendes ikke hvis temperaturen er i orden akkurat da. Et nytt varsel etter omstart av Home Assistant beholder tidspunktet feilen begynte. Faller sensoren ut et øyeblikk mens alarmen venter, begynner ventetiden på nytt. Har flere sensorer samme enhet, for eksempel tre følere på én Shelly, kommer det ett varsel per sensor når enheten faller ut. Automasjonen kjører i modus `parallel`, fordi sikkerhetsnettet venter i 15 eller 60 minutter. Dersom Pushover ikke er konfigurert, vil utsending feile stille uten påvirkning på andre systemer.

### 10.6 Varsling og debug info

Ingen debug-varsling. Alle varsler er informasjonsvarsler til bruker.

## 11. Dokumentasjon

- Blueprint: https://github.com/surematu/WebHomeHelpFiles/blob/main/blueprints/automation/temperature_sensor_alarm.yaml
- Pushover script: [README_varsel_pushover.md](./README_varsel_pushover.md)
