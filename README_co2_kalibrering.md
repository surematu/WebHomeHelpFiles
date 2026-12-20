# CO2 – Automatisk kalibrering

## 1. Formål

Kalibrerer en CO2-sensor litt og litt om natten, slik at den viser riktig når lufta er frisk. Automasjonen finner det laveste nivået siste 7 døgn, sammenligner det med et mål (standard 450 ppm), og endrer selve sensoren noen få ppm om gangen til den treffer.

Det lages ingen ny sensor, og det trengs ingen hjelpere. Laget for Screek SCO2-30 (Sensirion SCD30). Det lages én automasjon per CO2-sensor.

## 2. Eksempler på bruk

- **Bedehus eller forsamlingslokale:** Salen brukes på søndager. Midt i uka er lufta nesten som ute, men sensoren viser 510 ppm. Automasjonen trekker den ned mot 450 i løpet av 2–3 uker.
- **Møterom og kontor:** Rommet er tomt hver natt. Sensoren holdes riktig av seg selv, år etter år.
- **Sensoren styrer en lufteluke eller ventilasjon:** Når sensoren viser riktig, åpner og lukker luka til rett tid.

## 3. FAQ – Ofte stilte spørsmål

**Blir sensoren helt nøyaktig?**
Nei, men god nok til å skille god luft fra dårlig luft. Skal den være helt nøyaktig, må den kalibreres for hånd i friluft.

**Hvorfor 450 ppm og ikke 400?**
Uteluft er i dag ca. 430 ppm. Et tomt rom ligger litt over det.

**Hvorfor endres den så lite om gangen?**
Da gjør det ikke noe om én natt er uvanlig. Det er lettere å rette noen få ppm enn et stort hopp.

**Hva om noen er i rommet om natten?**
Da gjøres ingenting den natten. Den prøver igjen neste natt.

**Passer den i et rom som alltid er i bruk?**
Nei. Rommet må stå tomt i flere timer minst én gang i uka. Ellers tror automasjonen at brukt luft er frisk luft.

**Husker sensoren kalibreringen etter strømbrudd?**
Ja, den lagres i sensoren.

**Hvordan ser jeg hva den har gjort?**
Åpne automasjonen i Home Assistant og se i loggboken. Der står det én linje per natt.

## 4. Hva slags info trengs

- CO2-sensoren (viser ppm).
- Navnet på handlingen som kalibrerer den. Finn den under Utviklerverktøy → Handlinger. Søk etter «calibrate_sco2_value».

## 5. Innstillinger

**CO2-sensor:**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| CO2-sensor | – | Sensoren som skal kalibreres |
| Handling som kalibrerer sensoren | – | F.eks. `esphome.screek_co2_sensor_30_xxxxxx_calibrate_sco2_value`. Må høre til samme sensor |

**Innstillinger:**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Mål for laveste nivå | 450 ppm | Hva sensoren skal vise når rommet har stått tomt lenge |
| Største endring per døgn | 5 ppm | Hvor mye den høyst endres per natt |
| Godt nok | 10 ppm | Er avviket så lite, endres ingenting |
| Antall døgn det ses tilbake | 7 | Det laveste nivået i perioden brukes |
| Klokkeslett | 04:00 | Når det kalibreres |
| Prøvemodus | AV | PÅ: skriver hva den ville gjort, men rører ikke sensoren |

**Sikkerhet:**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Største avvik som rettes automatisk | 150 ppm | Er avviket større, gjøres ingenting. Kalibrer da for hånd |
| Stabilt nivå – største endring siste halvtime | 20 ppm | Nivået må ligge rolig |
| Tomt rom – høyst så mye over det laveste nivået | 100 ppm | Er nivået høyere, er det folk i rommet eller brukt luft |
| Kontroll etterpå – største avvik | 50 ppm | Viser sensoren noe helt annet etterpå, slår automasjonen seg av |

**Varsling (Valgfri):**

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Pushover destination | pushover | Mottakergruppe. La stå tomt for å slå av varsling |
| Pushover priority | −1 | Uten lyd, fordi det skjer om natten |
| Levetid varsel (timer) | 168 | Hvor lenge varselet er synlig |
| Send varsel ved manuell kjøring | AV | Sender resultatet når du kjører den selv |

## 6. Funksjonsbeskrivelse

Hver natt kl. 04:00:

1. Finner det laveste timesnittet siste 7 døgn og siste døgn.
2. Regner ut avviket fra målet.
   - Viser sensoren for høyt, brukes det laveste nivået i hele perioden. Et døgn med mye folk teller da ikke som feil.
   - Viser den for lavt, brukes bare siste døgn.
3. Velger et steg: avviket delt på antall døgn, minst 2 og høyst 5 ppm. Er avviket 10 ppm eller mindre, gjøres ingenting.
4. Sjekker at rommet er tomt, at nivået er stabilt, og at det er nok historikk.
5. Sender ny verdi til sensoren: nivået nå, pluss eller minus steget.
6. Venter 16 minutter og sjekker at sensoren viser omtrent den nye verdien.

## 7. Resultat

- **Sensoren selv** er endret med noen få ppm. Alt som bruker sensoren, får den riktigere verdien.
- **Loggboken** på automasjonen får én linje per natt. Loggboken på selve sensoren viser ikke slike linjer, fordi den er en målesensor.
- Gammel historikk endres ikke. Grafen viser derfor en rolig nedgang de første ukene.

## 8. Varsling

Vanlig kalibrering gir aldri varsel. Det varsles bare når noe er galt.

**Kontrollen etterpå feilet (automasjonen er slått av):**
> 🔴 CO2-kalibrering feilet
>
> CO2 Sensor: Kalibrert fra 513 til 508 ppm (−5 ppm). Laveste siste 7 døgn var 510, målet er 450. Kontroll etterpå: 700 ppm, ikke som ventet. Automasjonen er slått av.

**Avviket er for stort (høyst én gang i uka, onsdager):**
> 🟡 CO2-sensor bør kalibreres for hånd
>
> CO2 Sensor: Ikke kalibrert nå: avviket er for stort til å rettes automatisk (laveste 640 ppm, mål 450).

For å slå av varsling, tøm feltet «Pushover destination».

## 9. Annet

### 9.1 Kalibrere for hånd i friluft

1. Slå av automasjonen.
2. Sett sensoren ute, eller i et helt åpent vindu, i minst 10 minutter. Ikke pust på den.
3. Utviklerverktøy → Handlinger → handlingen «…calibrate_sco2_value». Skriv 430 og trykk «Utfør handling».
4. Sett sensoren tilbake og slå på automasjonen igjen.

### 9.2 Plassering

Sensoren bør ikke henge rett under en varmepumpe, ved en dør eller ved en luke. Trekk gir hopp i målingen. Hodehøyde når folk sitter, er best.

## 10. Avansert

### 10.1 Forutsettninger

- Home Assistant 2025.11 eller nyere (bruker handlingen `recorder.get_statistics`).
- CO2-sensor med `state_class: measurement`, så den får langtidsstatistikk.
- ESPHome-handling med feltet `new_co2_ppm` som kaller `scd30.force_recalibration_with_reference`. Finnes i Screek SCO2-30.
- `automatic_self_calibration: false` i sensoren. Det er slik i kildekoden til Screek SCO2-30. Er den på, overstyrer de to hverandre.
- `script.varsel_pushover_send_melding_webhome` hvis varsling skal brukes.

Ingen hjelpere eller packages.

### 10.2 Eksempler

```yaml
alias: CO2 (Hovedsal) - Kalibrering
use_blueprint:
  path: surematu/co2_kalibrering.yaml
  input:
    co2_sensor: sensor.hovedsal_sensor_bakerst_scd30_co2
    kalibrer_handling: esphome.screek_co2_sensor_30_a85560_calibrate_sco2_value
    pushover_destination: ""   # ingen varsling
```

**Installasjon på et nytt anlegg:**

1. Importer blueprinten.
2. Lag én automasjon per CO2-sensor, først med prøvemodus PÅ.
3. Kjør den manuelt og les loggboken på automasjonen. Om dagen er det vanlig at den sier at rommet ikke er tomt.
4. Skru av prøvemodus.
5. Se i loggboken på automasjonen neste morgen at kontrollen er i orden.

### 10.3 Relevante automasjoner og script

| Blueprint | Formål |
|---|---|
| [varsel_pushover.yaml](./blueprints/scripts/varsel_pushover.yaml) | Felles script for Pushover-utsending |

### 10.4 Beregnede verdier og variabler

| Variabel | Beskrivelse |
|---|---|
| `laveste_periode` | Laveste timesnitt i perioden (styrer steg ned) |
| `laveste_dogn` | Laveste timesnitt siste 24 timer (styrer steg opp) |
| `niva_naa` | Snitt av de to siste 5-minuttersperiodene |
| `spredning_naa` | Høyeste minus laveste 5-minutters snitt siste halvtime |
| `steg_ned` / `steg_opp` | `avvik / antall døgn`, avgrenset til 2–`maks_steg_ppm` |
| `ny_verdi_ppm` | Verdien som sendes til sensoren: `niva_naa + steg` |
| `hindring` | Hvorfor det ikke kalibreres nå. Tom når alt er i orden |
| `beslutning` | `kalibrer`, `prøvemodus`, `godt nok` eller `hindret` |
| `kontroll` | `ok`, `feil` eller `mangler` (ingen målinger etterpå) |

**Hvorfor to ulike perioder:** Etter et steg ned kommer nye lave verdier neste natt, så det laveste i perioden følger med. Etter et steg opp blir de gamle lave verdiene liggende i 7 døgn. Ble de brukt, ville sensoren blitt justert for mye opp.

**Hvor fort:** Simulert med 4 ppm støy per kalibrering bruker den ca. 17 døgn på å rette 65 ppm, og ligger etterpå normalt innenfor ±15 ppm av riktig verdi.

**Hva som skjer i sensoren:** Verdien sendes som tvungen kalibrering (FRC). Sensoren flytter kalibreringskurven slik at nivået akkurat nå tilsvarer verdien den får, og lagrer den. Sensirion godtar 400–2000 ppm.

### 10.5 Feilhåndtering

| Situasjon | Håndtering |
|---|---|
| Sensoren er utilgjengelig | Ingen kalibrering. Prøver neste natt |
| Mindre enn 70 % av timene i perioden har data | Ingen kalibrering |
| Folk i rommet, brukt luft eller ustabilt nivå | Ingen kalibrering |
| Avviket er større enn 150 ppm | Ingen kalibrering. Varsles på onsdager |
| Sensoren viser noe annet enn ventet etterpå | Automasjonen slår seg av og varsler |
| Ingen målinger etterpå (f.eks. Wi-Fi borte) | Skrives i loggboken. Automasjonen står på |
| Feil navn på handlingen | Kjøringen stopper med feil i trace. Sensoren er ikke endret |

Har en kalibrering gått galt: kalibrer for hånd (9.1) og slå på automasjonen igjen.

### 10.6 Varsling og debug info

- Alle steg er synlige i trace. De 30 siste kjøringene beholdes, altså ca. én måned.
- Prøvemodus regner ut alt, men stopper før sensoren endres.

## 11. Dokumentasjon

- Blueprint: https://github.com/surematu/WebHomeHelpFiles/blob/main/blueprints/automation/co2_kalibrering.yaml
- Pushover script: [README_varsel_pushover.md](./README_varsel_pushover.md)
- Sensirion – feltkalibrering av SCD30: https://sensirion.com/en/media/documents/33C09C07/620638B8/Sensirion_SCD30_Field_Calibration.pdf
- ESPHome – SCD30: https://esphome.io/components/sensor/scd30/
- Screek SCO2-30 – kildekode: https://github.com/screekworkshop/screek-co2-sensor-sco2-30
