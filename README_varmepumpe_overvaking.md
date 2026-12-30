# Varmepumpe - Overvåking – jobber den, og blir det varmt nok?

## 1. Formål

Overvåker en varmepumpe som varmer vann (tappevann eller vannbåren varme) med to enkle sjekker:

1. **Jobber den?** Varmepumpa jobber når effekten er over en grense og tur er varmere enn retur. Feil når den ikke har jobbet på et visst antall timer.
2. **Blir det varmt nok?** Temperaturene skal over en grense med jevne mellomrom. Feil når de ikke har vært over grensen på et visst antall timer.

Tåler at varmepumpa står om natta, og at vannet bruker tid på å bli varmt om morgenen. Skriver «OK» eller hva som er feil i en feiltekst, og varsler selv med Pushover eller via en fellesrobot.

## 2. Eksempler på bruk

- **Varmepumpe som står om natta (støy):** står i 11 timer hver natt. «Feil når den ikke har jobbet på» settes til 14 timer. Da gir natta ingen alarm, men en varmepumpe som ikke starter om morgenen varsles etter 14 timer.
- **Varmepumpe som går hele døgnet:** «Feil når den ikke har jobbet på» kan stå på 6 timer.
- **Varmepumpe som går, men ikke gir varme:** den trekker strøm, men tur er ikke varmere enn retur. Da regnes den ikke som i gang, og sjekk 1 slår ut.
- **Varmepumpe som går, men ikke klarer temperaturen:** sjekk 1 er i orden, men vannet blir aldri varmt nok. Da slår sjekk 2 ut etter 24–30 timer.

## 3. FAQ – Ofte stilte spørsmål

**Hvorfor to sjekker?**
Sjekk 1 er rask og ser om varmepumpa i det hele tatt jobber. Sjekk 2 er treg og ser om den over tid klarer å gjøre vannet varmt. Sammen fanger de både stopp og dårlig ytelse.

**Varmepumpa står om natta. Får jeg alarm da?**
Nei, så lenge «Feil når den ikke har jobbet på» er lengre enn pausen. Legg på noen timer margin.

**Vannet er kaldt om morgenen. Får jeg alarm da?**
Nei. Sjekk 1 er i orden så snart varmepumpa starter. Sjekk 2 venter 24 timer eller mer, så vannet rekker å bli varmt.

**Hvordan finner jeg riktige grenser?**
Se på historikken for effekt, tur og retur et par døgn. Sett grensene midt mellom hvile og drift. For «Varmt nok»: velg en temperatur som nås hver dag når varmepumpa er frisk, og som ikke nås på dager den ikke virker.

**Hva skjer hvis en føler faller ut?**
Da står tiden stille for den sjekken. Det kommer ikke feil av at målingen mangler. Vil du ha varsel om følere som er borte, bruk en egen «Måling mangler»-sensor (se [packages/kontaktor_overvaking_status_eksempel.yaml](./packages/kontaktor_overvaking_status_eksempel.yaml)).

**Hva skjer når Home Assistant starter på nytt?**
Ingenting går tapt. «Sist jobbet» og «Sist varm nok» ligger i hjelpere. Tiden Home Assistant var nede teller ikke.

**Når går feilen av igjen?**
Ved første sjekk (hvert 5. minutt) der varmepumpa jobber og det har vært varmt nok.

## 4. Hva slags info trengs

- Effektmåling for varmepumpa.
- Temperatur på tur fra og retur til varmepumpa.
- Én eller flere temperaturer som skal bli varme (f.eks. tur og sirkulasjon til forvarmetank).
- Fire hjelpere (se §10.1).

## 5. Innstillinger

| Innstilling | Standard | Forklaring |
|---|---|---|
| Navn i varsel | Varmepumpe | Står i tittelen på varselet |
| **Sjekk 1 – Jobber den?** | | |
| Effekt varmepumpe | – | Effektmåling (W eller kW) |
| Effekt når den jobber (over) | 1 000 W | Midt mellom hvile og drift. Stor varmepumpe som hviler på 3 kW og går på 15–25 kW: 10 000 W |
| Tur fra varmepumpa | – | Temperatur ut av varmepumpa |
| Retur til varmepumpa | – | Temperatur tilbake til varmepumpa |
| Tur minst så mye varmere enn retur | 2 °C | Midt mellom forskjellen i hvile og i drift |
| Feil når den ikke har jobbet på | 6 timer | Lengste normale pause pluss margin. Står om natta i 11 timer: 14 timer |
| **Sjekk 2 – Blir det varmt nok?** | | |
| Temperaturer som skal bli varme | – | Én eller flere. Alle må være over grensen samtidig |
| Varmt nok (over) | 35 °C | Nås hver dag når varmepumpa er frisk, og ikke når den ikke virker |
| Feil når det ikke har vært varmt nok på | 24 timer | Står om natta: 30 timer |
| **Hjelpere** | | |
| Sist jobbet | – | Dato og klokke-hjelper |
| Sist varm nok | – | Dato og klokke-hjelper |
| Feil-hjelper | – | Bryter-hjelper. PÅ ved feil |
| Feiltekst-hjelper | – | Tekst-hjelper, maks 255 tegn |
| **Varsling (Valgfri)** | | |
| Pushover destination (valgfri) | pushover | Trengs normalt ikke å justeres. Ved flere ulike grupper kan denne justeres slik at den blir sendt ulikt |
| Pushover priority | 1 | −2 (Sendes uten varsling), −1 (varsling uten lyd), 0 (Varsel med lyd), 1 (Høy prioritet, rødt varsel, omgår stilleperiode), 2 (nødvarsel som gjentas til det bekreftes) |
| Levetid varsel (timer) | 168 | Hvor lenge skal varslet være synlig før det forsvinner? |
| Fellesrobot (valgfri) | tom | Er den valgt og PÅ, sender ikke denne automasjonen egne varsler |
| Send varsel når feilen er over | på | «OK igjen» |
| Send varsel ved manuell kjøring | av | Sett til true for å sende varsel når automasjonen kjøres manuelt. Sett til false for å ikke sende varsel ved manuell kjøring |

Levetiden regnes om fra timer til sekunder av Pushover-skriptet.

## 6. Funksjonsbeskrivelse

Automasjonen kjører hvert 5. minutt.

**Sjekk 1 – Jobber den?**
- Varmepumpa jobber når effekten er over grensen **og** tur er minst så mye varmere enn retur som innstilt.
- Jobber den, settes «Sist jobbet» til nå.
- Feil når «Sist jobbet» er eldre enn innstilt antall timer.

**Sjekk 2 – Blir det varmt nok?**
- Det er varmt nok når alle de valgte temperaturene er over grensen samtidig.
- Er det varmt nok, settes «Sist varm nok» til nå.
- Feil når «Sist varm nok» er eldre enn innstilt antall timer.

**Felles**
- Slår én av sjekkene ut, slås feil-hjelperen PÅ og feilteksten sier hva som er feil.
- Er begge i orden, slås feil-hjelperen AV og feilteksten blir «OK».
- Mangler en måling, står tiden stille for den sjekken.
- Har automasjonen stått i mer enn 15 minutter (Home Assistant nede, eller automasjonen slått av), teller ikke den tiden.

## 7. Resultat

| Skrives til | Innhold |
|---|---|
| Sist jobbet | Siste tidspunkt varmepumpa jobbet |
| Sist varm nok | Siste tidspunkt alle temperaturene var over grensen |
| Feil-hjelper | PÅ ved feil, AV når alt er i orden |
| Feiltekst-hjelper | «OK», eller f.eks. «Har ikke gått på over 14 timer (effekt 3,0 kW, tur 9 °C, retur 9 °C)» |

## 8. Varsling

Sendes bare når fellesrobot ikke er valgt, eller fellesroboten er AV.

| Når | Tittel | Melding |
|---|---|---|
| Ny feil | 🔔 Varmepumpe RS50-54 feil | Har ikke gått på over 14 timer (effekt 3,0 kW, tur 9 °C, retur 9 °C) |
| Ny feil | 🔔 Varmepumpe RS50-54 feil | Har ikke vært over 38 °C på over 30 timer (nå 28 °C og 27 °C) |
| Feilen er over | ✅ Varmepumpe RS50-54 OK igjen | Varmepumpa jobber og blir varm nok igjen. |

Med fellesrobot («Kontaktor - Fellesfeil varsel») sendes feil, ukentlig påminnelse og «OK igjen» derfra. Se §10.2.

## 9. Annet

- Endres nattpausen på varmepumpa, må «Feil når den ikke har jobbet på» følge med.
- Tallene i parentes i feilteksten oppdateres hvert 5. minutt. Det gir ikke nytt varsel.
- Automasjonen styrer ikke varmepumpa. Den bare overvåker.

## 10. Avansert

### 10.1 Forutsettninger

- `script.varsel_pushover_send_melding_webhome` ([README_varsel_pushover.md](./README_varsel_pushover.md)).
- Fire hjelpere per varmepumpe:

| Hjelper | Type | Merknad |
|---|---|---|
| `input_datetime.<navn>_sist_jobbet` | Dato og klokkeslett | Ny hjelper får dagens dato kl. 00:00. Det er i orden |
| `input_datetime.<navn>_sist_varm_nok` | Dato og klokkeslett | Sett den gjerne til sist det faktisk var varmt nok (se historikken) |
| `input_boolean.<navn>_feil_hjelper` | Bryter | |
| `input_text.<navn>_feiltekst_hjelper` | Tekst | Maks 255 tegn, startverdi «OK» |

2000-01-01 eller eldre i en dato-hjelper betyr «ikke satt». Da starter tiden ved første kjøring.

### 10.2 Eksempler

**Automasjon (VToppen RS50-54, varmepumpa står om natta):**

```yaml
alias: Tappevann - RS50-54 Varmepumpe - Robot
use_blueprint:
  path: surematu/varmepumpe_overvaking.yaml
  input:
    pump_name: Varmepumpe RS50-54
    power_sensor: sensor.tavle_rs52_vp_rs52_434_002_xi4_effekt_kalkulert
    power_limit: 10000
    supply_sensor: sensor.tavle_rs52_vp_rs52_434_002_xi4_tur_vp_rs52_434_002_rt405
    return_sensor: sensor.tavle_rs52_vp_rs52_434_002_xi4_retur_vp_rs52_434_002_rt503
    min_delta: 2
    max_hours_idle: 14
    temp_sensors:
      - sensor.tavle_rs52_vp_rs52_434_002_xi4_tur_vp_rs52_434_002_rt405
      - sensor.tavle_rs52_vp_rs52_434_002_xi4_tur_rs52_434_002_rt404
    temp_limit: 38
    max_hours_cold: 30
    last_working: input_datetime.tappevann_rs50_54_varmepumpe_sist_jobbet
    last_warm: input_datetime.tappevann_rs50_54_varmepumpe_sist_varm_nok
    fault_helper: input_boolean.tappevann_rs50_54_varmepumpe_feil_hjelper
    fault_text: input_text.tappevann_rs50_54_varmepumpe_feiltekst_hjelper
    common_robot: automation.tappevann_robot
```

Grunnlaget for tallene (målt 28.–30.12.2026): i hvile under 5 kW og 0,2 °C mellom tur og retur, i drift 14–25 kW og ca. 3,3 °C. Står ca. kl. 17:45–04:40 (11 timer). På dager varmepumpa ikke virket nådde tur høyst 34 °C, på friske dager 43–55 °C.

**Koble til fellesroboten («Andre feil»):** fellesroboten leser en `binary_sensor` og en `sensor` med samme ID pluss «tekst». Lag to mal-hjelpere som speiler hjelperne, og legg feilsensoren i «Andre feil»:

```yaml
template:
  - binary_sensor:
      - name: "Tappevann - RS50-54 Varmepumpe"        # → binary_sensor.tappevann_rs50_54_varmepumpe_feil
        device_class: problem
        state: "{{ is_state('input_boolean.tappevann_rs50_54_varmepumpe_feil_hjelper', 'on') }}"
  - sensor:
      - name: "Tappevann - RS50-54 Varmepumpe feiltekst"   # → sensor.tappevann_rs50_54_varmepumpe_feiltekst
        state: "{{ states('input_text.tappevann_rs50_54_varmepumpe_feiltekst_hjelper') }}"
```

Ingen forsinkelse i mal-hjelperne. Forsinkelsen ligger i blueprinten.

### 10.3 Relevante automasjoner og script

| Fil | Hvorfor |
|---|---|
| `blueprints/scripts/varsel_pushover.yaml` | Sender varslene |
| `kontaktor_fellesfeil.yaml` | Fellesrobot som kan varsle for hele anlegget, med ukentlig påminnelse |
| `webhome_watchdog.yaml` | Kan slå automasjonen på igjen hvis den blir slått av |

### 10.4 Beregnede verdier og variabler

| Steg | Variabel | Innhold |
|---|---|---|
| 2 | `gap_s`, `was_stopped` | Sekunder siden forrige kjøring. Over 900 = automasjonen har stått |
| 3 | `power_w`, `supply_c`, `return_c`, `delta_c` | Målingene. kW regnes om til W |
| 4 | `power_ok`, `delta_ok`, `working_now` | Jobber den nå |
| 5–6 | `temp_values`, `lowest_temp`, `warm_now` | Er det varmt nok nå |
| 7 | `working_new_ts`, `hours_since_working` | Sist jobbet, og timer siden |
| 8 | `warm_new_ts`, `hours_since_warm` | Sist varm nok, og timer siden |
| 11 | `fault_idle`, `fault_cold`, `fault_now` | Hvilken sjekk som slår ut |
| 12 | `fault_text_new` | Teksten som skrives |
| 15 | `can_notify` | Om automasjonen varsler selv |

### 10.5 Feilhåndtering

| Situasjon | Hva skjer |
|---|---|
| En måling er «ukjent» eller «utilgjengelig» | Tidspunktet for den sjekken flyttes like langt fram som tiden som går. Ingen feil |
| Home Assistant nede, eller automasjonen slått av | Begge tidspunktene flyttes fram med tiden den sto |
| Dato-hjelper ikke satt | Tiden starter ved første kjøring |
| Fellesroboten er AV | Automasjonen varsler selv |

### 10.6 Varsling og debug info

Ingen debug-varsler. Feilsøk i trace: alle mellomverdier står som egne variabler (se §10.4). De 20 siste kjøringene lagres.

## 11. Dokumentasjon

- [Home Assistant – Automation blueprints](https://www.home-assistant.io/docs/automation/using_blueprints/)
- [Home Assistant – Input Datetime](https://www.home-assistant.io/integrations/input_datetime/)
- [README_kontaktor_fellesfeil.md](./README_kontaktor_fellesfeil.md)
- [README_kontaktor_installasjon.md](./README_kontaktor_installasjon.md)
