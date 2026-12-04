# WebHome – Oppstart – varsler om strømbrudd, uventet stopp og planlagt omstart

## 1. Formål

Varsler når Home Assistant har startet, og sier hvorfor den var borte. Én automasjon per Home Assistant:

- **Uventet stopp:** «⚡ Startet etter strømbrudd eller uventet stopp» (rødt), med «Borte fra ca. 08:24 til 08:38 (14 min)».
- **Planlagt omstart:** «🟢 Startet etter planlagt omstart» (rødt, kommer på SMS som varselet om at anlegget ble stoppet).
- **Oppfølging:** 15 minutter etter en uventet start sendes en liste over enheter som fortsatt er utilgjengelige.
- **Ustabil strøm:** rødt varsel ved to eller flere uventede starter på 24 timer.

Varselet sendes først når internett er oppe igjen. Trenger pakken [packages/webhome_oppstart.yaml](./packages/webhome_oppstart.yaml).

## 2. Eksempler på bruk

- **Strømbrudd om natten:** strømmen går 02:10 og kommer tilbake 02:40. Når ruteren er oppe igjen, kommer «⚡ Startet etter strømbrudd eller uventet stopp – Borte fra ca. 02:10 til 02:42 (32 min)». Et kvarter senere kommer «🔴 Varmepumpe kom ikke tilbake» hvis varmepumpen fortsatt er utilgjengelig.
- **Oppdatering av Home Assistant:** WebHome oppdaterer og starter på nytt. Varselet om omstart er rødt, og «🟢 Startet etter planlagt omstart» kommer også rødt når anlegget er oppe igjen. Da havner «går ned» og «oppe igjen» i samme liste og på SMS.
- **Sikring som slår ut flere ganger:** to strømbrudd samme døgn gir i tillegg «⚡ Ustabil strøm – 2 uventede starter siste 24 timer».
- **Home Assistant krasjer:** maskinen har strøm, men Home Assistant stopper og startes på nytt. Varselet heter da «⚡ Startet etter uventet stopp» og sier at maskinen hadde strøm hele tiden.

## 3. FAQ – Ofte stilte spørsmål

**Hvordan vet den at det var strømbrudd?**
Den vet at stoppen var uventet, og at maskinen har startet på nytt. Det er nesten alltid strømbrudd, men kan også være at noen dro ut kontakten eller at maskinen hang seg. Derfor står det «strømbrudd eller uventet stopp». Bare en UPS kan si sikkert at strømmen var borte.

**Hvorfor står det «ca.» foran tidspunktet?**
Home Assistant noterer hvert minutt at den er i gang. Stoppen skjedde derfor inntil ett minutt etter tidspunktet i varselet.

**Hvorfor kom varselet flere minutter etter at strømmen kom tilbake?**
Ruteren bruker ofte lengre tid på å starte enn Home Assistant. Varselet venter til internett virker. Tidspunktene i varselet er likevel riktige.

**Hvorfor fikk jeg ikke varsel mens strømmen var borte?**
Uten strøm kan ikke Home Assistant sende noe. Varsel mens anlegget er borte kommer fra WebHome sin overvåkning («🔴 OFFLINE – WebHome når ikke smarthuset»), som følger med utenfra.

**Hva er «enheter som ikke kom tilbake»?**
Enheter der alt fortsatt er utilgjengelig 15 minutter etter oppstart, for eksempel en varmepumpe som ikke har koblet seg til nettet igjen. Er alle tilbake, kommer det ikke noe varsel.

**En enhet som alltid er avslått står i listen. Hva gjør jeg?**
Legg den i «Enheter som holdes utenfor», eller gi den «Offline reglemessig» i navnet.

**Hva skjer når jeg kjører automasjonen manuelt?**
Den sender en kort status (sist i live, når maskinen startet, antall uventede starter) og endrer ingenting.

## 4. Hva slags info trengs

- Ingenting må velges for standard bruk. Alle innstillinger har standardverdier.
- Pakken `packages/webhome_oppstart.yaml` må ligge i Home Assistant, se 10.1.
- Scriptet `script.varsel_pushover_send_melding_webhome` (for varsling).

## 5. Innstillinger

| Innstilling | Standard | Forklaring |
|---|---:|---|
| Send varsel etter planlagt omstart | På | «🟢 Startet etter planlagt omstart». Av = bare varsel etter uventet stopp |
| Vent før varsel (sekunder) | 30 | Ventetid etter oppstart før varselet sendes. Deretter ventes det på internett |
| Sjekk enheter etter uventet start | På | Sender listen over enheter som ikke kom tilbake |
| Sjekk etter (minutter) | 15 | Hvor lenge etter oppstart enhetene sjekkes |
| Enheter som holdes utenfor | (ingen) | Enheter som ikke skal stå i listen |
| Hold utenfor enheter med denne teksten i navnet | Offline reglemessig | Enheter med teksten i navnet tas ikke med |
| Pushover priority - enheter som ikke kom tilbake | 1 | Rødt varsel |
| Varsle ved gjentatte uventede starter | På | «⚡ Ustabil strøm» |
| Antall uventede starter | 2 | Så mange må det være før varselet sendes |
| Innenfor (timer) | 24 | Tidsrommet de telles i |
| Pushover priority - ustabil strøm | 1 | Rødt varsel |

<details>
<summary>Varsling (Valgfri)</summary>

| Innstilling | Standard | Forklaring |
|---|---:|---|
| **Pushover destination (valgfri)** | pushover | Trengs normalt ikke å justeres. Ved flere ulike grupper kan denne justeres slik at den blir sendt ulikt. |
| **Pushover priority** | 1 | Gjelder varsel etter strømbrudd eller uventet stopp. −2 (Sendes uten varsling), −1 (varsling uten lyd), 0 (Varsel med lyd), 1 (Høy prioritet, rødt varsel, omgår stilleperiode), 2 (nødvarsel som gjentas til det bekreftes). |
| **Pushover priority - planlagt omstart** | 1 | Samme skala. Bør være lik prioriteten på varselet som sendes når Home Assistant stoppes, slik at «oppe igjen» kommer samme sted som «går ned». |
| **Levetid varsel (timer)** | 168 | Hvor lenge skal varslet være synlig før det forsvinner? Verdien i Pushover-pakken er i sekunder, så scriptet regner om fra timer til sekunder. |
| **Levetid varsel - planlagt omstart (timer)** | 24 | Hvor lenge varselet etter planlagt omstart er synlig. |
| **Send varsel ved manuell kjøring** | På | Sett til true for å sende varsel når automasjonen kjøres manuelt. Sett til false for å ikke sende varsel ved manuell kjøring. |

</details>

## 6. Funksjonsbeskrivelse

**Mens Home Assistant er i gang**
- En liten fil får nytt tidspunkt hvert minutt («sist i live»). Det gjør pakken, ikke automasjonen.

**Når Home Assistant stoppes ryddig** (omstart fra menyen, oppdatering, omstart av maskinen)
- Automasjonen skriver et merke med tidspunktet («ryddig stopp»).

**Når Home Assistant har startet**
1. Leser «sist i live», merket for ryddig stopp, hvor lenge maskinen har vært på, og tidligere uventede starter. Merket fjernes.
2. Slipper til «sist i live» igjen.
3. Venter 30 sekunder, og deretter til Pushover kan nås (prøver hvert 30. sekund i inntil 15 minutter).
4. Avgjør hva slags stopp det var:

| Merke for ryddig stopp | Maskinen startet på nytt | Resultat |
|---|---|---|
| Finnes | Ja eller nei | Planlagt omstart |
| Mangler | Ja | Strømbrudd eller uventet stopp |
| Mangler | Nei | Uventet stopp (maskinen hadde strøm) |
| «Sist i live» finnes ikke | – | Første oppstart etter installasjon |

5. Sender oppstartsvarselet.
6. Etter en uventet start: lagrer tidspunktet, og sender «Ustabil strøm» når det er to eller flere i løpet av 24 timer.
7. Etter en uventet start: venter til 15 minutter etter oppstart, og sender listen over enheter der alt fortsatt er utilgjengelig.

## 7. Resultat

- Pushover-varsler, se 8.
- `input_boolean.webhome_oppstart_klar` er PÅ når oppstarten er lest. Den er alltid AV rett etter oppstart.
- `sensor.webhome_oppstart_sist_i_live` viser når «sist i live» sist ble skrevet.
- Tre små filer i `/config`, se 10.4. Ingenting annet skrives.

## 8. Varsling

Varsling er aktiv som standard.

**Strømbrudd eller uventet stopp** (rødt)
> ⚡ Startet etter strømbrudd eller uventet stopp
> Smarthuset har startet igjen etter at maskinen mistet strømmen eller stoppet uventet.
>
> Borte fra ca. 08:24 til 08:38 (14 min). Maskinen startet 08:36.
>
> Om 15 minutter sjekkes det om alle enheter er tilbake.

**Uventet stopp der maskinen hadde strøm** (rødt)
> ⚡ Startet etter uventet stopp
> Home Assistant stoppet uventet og har startet igjen. Maskinen hadde strøm hele tiden.
>
> Borte fra ca. 08:24 til 08:26 (2 min).

**Planlagt omstart** (rødt, forsvinner etter 1 dag)
> 🟢 Startet etter planlagt omstart
> Smarthuset er i gang igjen etter en planlagt omstart. Alt fungerer normalt.
>
> Borte fra 07:57 til 08:00 (3 min).

**Enheter som ikke kom tilbake** (rødt)
> 🔴 2 enheter kom ikke tilbake
> Fortsatt utilgjengelig 15 minutter etter at smarthuset startet etter strømbrudd eller uventet stopp:
> - Varmepumpe
> - Varmtvann (Bad Utleie)

**Ustabil strøm** (rødt)
> ⚡ Ustabil strøm – 2 uventede starter siste 24 timer
> Smarthuset har startet uventet 2 ganger på 24 timer. Det tyder på ustabil strøm, eller at maskinen har et problem.
>
> Uventede starter:
> - 3.12. kl. 08:38
> - 3.12. kl. 14:02

**Første oppstart etter installasjon** (uten lyd)
> 🟢 Oppstartsvarsel er tatt i bruk

### 8.1 Eksempler: hva som kommer i ulike situasjoner

Varsler kommer fra to steder:

- **HA** = denne automasjonen i Home Assistant. Den vet *hvorfor* anlegget var borte.
- **Portalen** = WebHome sin overvåkning utenfra (Cloudflare, `webhome-tunnelvakt`). Den vet *at* anlegget ikke kunne nås, også når Home Assistant er uten strøm.

Eksemplene gjelder et anlegg med 15 minutters ventetid i portalen. «Pri» er Pushover-prioritet: 1 er rødt og gir SMS, 0 er vanlig varsel, −1 er uten lyd. Røde varsler i samme 10-minutters runde samles til én SMS.

Varselet «🛑 Restart» sendes av en lokal automasjon på hvert anlegg når Home Assistant stoppes ryddig. Det er ikke en del av dette blueprintet.

**Eksempel 1 – Planlagt omstart, 3 minutter**

| Kl. | Fra | Varsel | Pri |
|---|---|---|---:|
| 10:00 | HA (lokal) | 🛑 Restart – «Vi utfører vedlikehold og testing. Server blir restart og alle funksjoner vil stoppe å fungere inntill vi får drift igjen.» | 1 |
| 10:03 | HA | 🟢 Startet etter planlagt omstart – «Smarthuset er i gang igjen etter en planlagt omstart. Alt fungerer normalt. Borte fra 10:00 til 10:03 (3 min).» | 1 |

Portalen sier ingenting, fordi anlegget var borte i under 5 minutter. «Går ned» og «oppe igjen» er begge røde og kommer på SMS.

**Eksempel 2 – Oppdatering som tar 8 minutter**

| Kl. | Fra | Varsel | Pri |
|---|---|---|---:|
| 10:00 | HA (lokal) | 🛑 Restart | 1 |
| 10:08 | Portalen | 🟡 WebHome fikk ikke kontakt 10:00–10:08 (8 min) – «WebHome fikk ikke kontakt med smarthuset ditt en kort stund, og har kontakt igjen. Du trenger ikke gjøre noe. … Uten kontakt 4.12. kl. 10:00 – 4.12. kl. 10:08 (8m).» | 0 |
| 10:08 | HA | 🟢 Startet etter planlagt omstart – «… Borte fra 10:00 til 10:08 (8 min).» | 1 |

**Eksempel 3 – Strømbrudd på 11 minutter** (JanTon 3.12.2026)

| Kl. | Fra | Varsel | Pri |
|---|---|---|---:|
| 08:23 | – | Strømmen går. Ingen kan varsle | |
| 08:38 | Portalen | 🟡 WebHome fikk ikke kontakt 08:24–08:38 (14 min) – «… Uten kontakt 3.12. kl. 08:24 – 3.12. kl. 08:38 (14m).» | 0 |
| 08:48 | HA | ⚡ Startet etter strømbrudd eller uventet stopp – «Smarthuset har startet igjen etter at maskinen mistet strømmen eller stoppet uventet. Borte fra ca. 08:23 til 08:47 (24 min). Maskinen startet 08:34. Om 15 minutter sjekkes det om alle enheter er tilbake.» | 1 |
| 09:02 | HA | 🔴 Varmepumpe kom ikke tilbake – «Fortsatt utilgjengelig 15 minutter etter at smarthuset startet etter strømbrudd eller uventet stopp: - Varmepumpe» (bare når noe mangler) | 1 |

Tidsrommene er ulike fordi de måler ulike ting. Portalen måler når anlegget svarer utenfra. HA måler fra den sist var i gang til den er ferdig startet.

**Eksempel 4 – Strømbrudd på 40 minutter**

| Kl. | Fra | Varsel | Pri |
|---|---|---|---:|
| 02:10 | – | Strømmen går | |
| 02:25 | Portalen | 🔴 OFFLINE – WebHome når ikke smarthuset – «WebHome klarer ikke å nå smarthuset ditt via internett. Dette betyr kun at vi ikke når utstyret ditt utenfra. Hvis det bare er internettlinjen som er nede skal det meste fungere lokalt, og på skjermer i huset ditt. … WebHome mistet kontakten 4.12. kl. 02:10.» | 1 |
| 02:53 | Portalen | 🟢 ONLINE – WebHome får kontakt igjen – «WebHome får kontakt med smarthuset ditt igjen. Uten kontakt 4.12. kl. 02:10 – 4.12. kl. 02:53 (43m).» | 1 |
| 02:55 | HA | ⚡ Startet etter strømbrudd eller uventet stopp – «… Borte fra ca. 02:10 til 02:54 (44 min). Maskinen startet 02:50. …» | 1 |
| 03:09 | HA | 🔴 2 enheter kom ikke tilbake – «… - Varmepumpe - Varmtvann (Bad Utleie)» (bare når noe mangler) | 1 |

**Eksempel 5 – Nytt strømbrudd samme dag**

Som eksempel 3, og i tillegg samtidig med ⚡-varselet:

| Kl. | Fra | Varsel | Pri |
|---|---|---|---:|
| 14:03 | HA | ⚡ Ustabil strøm – 2 uventede starter siste 24 timer – «Smarthuset har startet uventet 2 ganger på 24 timer. Det tyder på ustabil strøm, eller at maskinen har et problem. Uventede starter: - 3.12. kl. 08:47 - 3.12. kl. 14:02» | 1 |

**Eksempel 6 – Bare internett er borte** (Home Assistant går hele tiden)

| Varighet | Fra | Varsel | Pri |
|---|---|---|---:|
| 3 min | – | Ingenting | |
| 7 min | Portalen | 🟡 WebHome fikk ikke kontakt 12:00–12:07 (7 min) | 0 |
| 20 min | Portalen | 🔴 OFFLINE – WebHome når ikke smarthuset etter 15 minutter, og 🟢 ONLINE – WebHome får kontakt igjen når kontakten er tilbake | 1 + 1 |

HA sier ingenting, fordi den aldri stoppet.

**Eksempel 7 – Home Assistant krasjer, maskinen har strøm**

| Kl. | Fra | Varsel | Pri |
|---|---|---|---:|
| 16:00 | – | Home Assistant stopper uten forvarsel | |
| 16:04 | HA | ⚡ Startet etter uventet stopp – «Home Assistant stoppet uventet og har startet igjen. Maskinen hadde strøm hele tiden. Borte fra ca. 16:00 til 16:04 (4 min). Om 15 minutter sjekkes det om alle enheter er tilbake.» | 1 |
| 16:19 | HA | 🔴 enheter kom ikke tilbake (bare når noe mangler) | 1 |

**Oversikt**

| Varsel | Fra | Når | Pri |
|---|---|---|---:|
| 🛑 Restart | HA (lokal) | Home Assistant stoppes ryddig | 1 |
| 🟢 Startet etter planlagt omstart | HA | Startet etter ryddig stopp | 1 |
| ⚡ Startet etter strømbrudd eller uventet stopp | HA | Startet, stoppen var uventet, maskinen startet på nytt | 1 |
| ⚡ Startet etter uventet stopp | HA | Som over, men maskinen hadde strøm | 1 |
| 🔴 N enheter kom ikke tilbake | HA | 15 minutter etter uventet start, bare når noe mangler | 1 |
| ⚡ Ustabil strøm | HA | To eller flere uventede starter på 24 timer | 1 |
| 🟡 WebHome fikk ikke kontakt 08:24–08:38 (14 min) | Portalen | Kontakt igjen etter 5–15 minutter | 0 |
| 🔴 OFFLINE – WebHome når ikke smarthuset | Portalen | Uten kontakt i 15 minutter | 1 |
| 🟢 ONLINE – WebHome får kontakt igjen | Portalen | Kontakt igjen etter et OFFLINE-varsel | 1 |

Tekstene fra portalen ligger i Cloudflare-workeren `webhome-tunnelvakt` (versjon 2.3 per 4.12.2026), ikke i dette repoet. Endres de der, må eksemplene her oppdateres.

## 9. Annet

- Automasjonen skal ligge i kategorien **WebHome_Default** og ha etiketten **WebHome_Default** (svart, `mdi:cog`), og hete **WebHome (Oppstart)**.
- Den erstatter lokale automasjoner som sender «🟢 Online – Alt fungerer normalt» ved oppstart. De skal skrus av eller slettes der de finnes, ellers kommer det to varsler.
- Nedetid sett utenfra varsles av WebHome-portalen (Cloudflare). De to utfyller hverandre: portalen sier at anlegget ikke kunne nås, denne automasjonen sier hvorfor. Se eksemplene i 8.1.
- «WebHome (WatchDog)» venter 6 minutter etter oppstart før den retter termostater. Den er uavhengig av denne automasjonen.

## 10. Avansert

### 10.1 Forutsettninger

- Home Assistant 2025.11 eller nyere, installert som Home Assistant OS eller i container (konfigurasjonen ligger i `/config`).
- **Pakken [packages/webhome_oppstart.yaml](./packages/webhome_oppstart.yaml)** kopiert til `/config/packages/`, og packages aktivert i `configuration.yaml`:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

- Home Assistant må startes på nytt etter at pakken er lagt inn. Pakken lager:

| Navn | Hva |
|---|---|
| `input_boolean.webhome_oppstart_klar` | AV ved oppstart, PÅ når automasjonen har lest filene |
| `sensor.webhome_oppstart_sist_i_live` | Viser siste skriving. Skriver filen «i live» hvert minutt |
| `shell_command.webhome_oppstart_i_live` | Skriver «sist i live» |
| `shell_command.webhome_oppstart_stopp` | Skriver merket for ryddig stopp |
| `shell_command.webhome_oppstart_les` | Leser alt ved oppstart og fjerner merket |
| `shell_command.webhome_oppstart_maskin_oppe` | Sekunder siden maskinen startet |
| `shell_command.webhome_oppstart_uventet` | Legger en uventet start til i listen |
| `shell_command.webhome_oppstart_nett` | Sjekker om Pushover kan nås |

- Navnene er hardkodet i blueprintet og må ikke endres.
- Script-blueprintet `varsel_pushover.yaml` (script `script.varsel_pushover_send_melding_webhome`). Mangler scriptet, hopper automasjonen over varselet og fortsetter.

**Installasjon på et nytt anlegg**
1. Kopier pakken til `/config/packages/webhome_oppstart.yaml` og sjekk at packages er aktivert.
2. Importer blueprintet `blueprints/automation/webhome_oppstart.yaml`.
3. Lag automasjonen «WebHome (Oppstart)» fra blueprintet med standardverdier. Sett kategori og etikett WebHome_Default.
4. Skru av eller slett lokal automasjon som sender «🟢 Online» ved oppstart.
5. Start Home Assistant på nytt. Første oppstart gir «🟢 Oppstartsvarsel er tatt i bruk».
6. Start på nytt én gang til. Da skal «🟢 Startet etter planlagt omstart» komme.

### 10.2 Eksempler

Automasjon fra blueprintet med standardverdier, og én enhet holdt utenfor:

```yaml
alias: WebHome (Oppstart)
description: ""
use_blueprint:
  path: surematu/webhome_oppstart.yaml
  input:
    oppfolging_ignorer_enheter:
      - 1f0c2a5e7d9b4c3a8e6f0a1b2c3d4e5f
```

### 10.3 Relevante automasjoner og script

| Blueprint / fil | Formål |
|---|---|
| [packages/webhome_oppstart.yaml](./packages/webhome_oppstart.yaml) | Kommandoene, hjelperen og «sist i live» som blueprintet bruker. |
| [varsel_pushover.yaml](./blueprints/scripts/varsel_pushover.yaml) | Felles script for å sende Pushover-varsler. Brukes for utsending. |
| [webhome_watchdog.yaml](./blueprints/automation/webhome_watchdog.yaml) | Retter termostater, Tailscale og Cloudflared. Venter 6 minutter etter oppstart. |
| [varsel_enhet.yaml](./blueprints/automation/varsel_enhet.yaml) | Løpende overvåkning av enheter. Har egen merking «uten signal etter restart». |

### 10.4 Beregnede verdier og variabler

**Filer i `/config`**

| Fil | Innhold |
|---|---|
| `.webhome_oppstart_i_live` | Tidspunktet (sekunder) Home Assistant sist var i gang. Skrives hvert minutt |
| `.webhome_oppstart_stopp` | Tidspunktet for ryddig stopp. Finnes bare fra stopp til neste oppstart |
| `.webhome_oppstart_uventet` | Tidspunktene for de 20 siste uventede startene, én per linje |

**Hvorfor filer og ikke hjelpere:** Home Assistant lagrer verdien på hjelpere til disk bare hvert 15. minutt og ved ryddig stopp. Etter et strømbrudd ville en hjelper vist et tidspunkt som kan være et kvarter for gammelt. En fil skrives med en gang.

**Hvorfor «klar»-hjelperen:** ved oppstart må automasjonen lese «sist i live» før den blir skrevet på nytt. `input_boolean.webhome_oppstart_klar` har `initial: false` og er derfor alltid AV etter oppstart. «Sist i live» skrives bare når den er PÅ.

**Hvorfor maskinens oppetid:** maskiner uten klokkebatteri kan ha feil klokke rett etter et strømbrudd, til klokken stilles over internett. Oppstartstidspunktet regnes derfor ut etter at internett er oppe, fra maskinens oppetid (`/proc/uptime`), som ikke påvirkes av at klokken stilles.

| Variabel | Beskrivelse |
|---|---|
| `i_live_ts`, `stopp_ts` | Det som ble lest fra filene. 0 = finnes ikke |
| `maskin_oppe_ved_start_s`, `maskin_oppe_naa_s` | Maskinens oppetid da kjøringen startet, og etter ventingen |
| `siden_start_s` | Sekunder siden Home Assistant startet (forskjellen mellom de to over) |
| `ha_startet_ts`, `maskin_startet_ts` | Når Home Assistant og maskinen startet |
| `ryddig_stopp` | True når merket finnes og er skrevet etter siste «i live» (3 minutters slingring) |
| `maskin_omstartet` | True når maskinen har startet etter at Home Assistant sist var i gang |
| `start_type` | `forste`, `planlagt`, `strombrudd` eller `uventet` |
| `borte_fra_ts`, `borte_min` | Fra merket ved planlagt omstart, ellers fra «sist i live». Minutter regnes fra hele minutter |
| `nett_ok`, `nett_forsok` | Om Pushover kunne nås, og hvor mange forsøk som trengtes |
| `uventet_i_tidsrom`, `uventet_antall`, `er_ustabil` | Uventede starter i tidsrommet, medregnet denne |
| `enheter_borte_id`, `enheter_borte_navn` | Enheter der alle entiteter er `unavailable`, før og etter at de som holdes utenfor er tatt bort |

**Lese trace:** automasjonen kjører bare når Home Assistant starter eller stopper, og ved manuell kjøring. Den lagrer de 30 siste kjøringene. En kjøring ved stopp har bare Steg 0. «Sist i live» hvert minutt gir ingen spor.

### 10.5 Feilhåndtering

- **Pakken mangler:** kommandoene finnes ikke. Stegene hoppes over, alt leses som 0, og det sendes «Oppstartsvarsel er tatt i bruk» ved hver oppstart. Legg inn pakken.
- **Internett kommer ikke:** etter 30 forsøk (15 minutter) sendes varselet likevel. Når ikke Pushover fram, går varselet tapt, men neste oppstart er ikke påvirket.
- **Strømbrudd under ventingen:** «klar» er satt før ventingen, så «sist i live» er riktig ved neste oppstart. Den uventede starten er ikke lagret, og telles ikke som ustabil strøm.
- **Stopp rett etter oppstart:** `mode: parallel` gjør at merket for ryddig stopp skrives selv om oppfølgingen fortsatt venter.
- **Automasjonen er skrudd av:** «sist i live» skrives ikke etter neste oppstart, og merket for ryddig stopp skrives ikke. Første oppstart etter at den er skrudd på igjen kan gi feil type og for lang «borte»-tid.
- **Enheter med en entitet som alltid er tilgjengelig** (f.eks. en diagnose-sensor fra integrasjonen) kommer ikke med i listen, fordi regelen er at alt på enheten er utilgjengelig.
- **Hard omstart av maskinen uten strømbrudd** (reset-knapp, maskinen hang seg) kan ikke skilles fra strømbrudd. Det gir «strømbrudd eller uventet stopp».

### 10.6 Varsling og debug info

Ingen debug-varsling. «Send varsel ved manuell kjøring» (på som standard) sender:

> 🔔 WebHome Oppstart (manuell kjøring)
> Sist i live: 3.12. kl. 20:52
> Maskinen startet: 22.11. kl. 03:18
> Uventede starter siste 24 timer: 0
> «I live» skrives: ja

Står «I live» skrives: nei, har ikke automasjonen kjørt etter siste oppstart. Sjekk at den er skrudd på.

### 10.7 Testet

Prøvd 3.12.2026 i Home Assistant 2026.2.3 (Core i et testmiljø, ikke på et kundeanlegg): første oppstart, ryddig stopp og start, brå stopp (prosessen drept) med og uten internett ved oppstart, etterlignet omstart av maskinen, tre uventede starter på rad, oppfølging med enheter som er utilgjengelige, holdt utenfor på navn og deaktivert, og manuell kjøring mens oppfølgingen ventet. Ikke prøvd: et ekte strømbrudd på Home Assistant OS.

## 11. Dokumentasjon

- Blueprint: https://github.com/surematu/WebHomeHelpFiles/blob/main/blueprints/automation/webhome_oppstart.yaml
- Pakke: https://github.com/surematu/WebHomeHelpFiles/blob/main/packages/webhome_oppstart.yaml
- Pushover script: [README_varsel_pushover.md](./README_varsel_pushover.md)
- Shell command i Home Assistant: https://www.home-assistant.io/integrations/shell_command/
- Packages i Home Assistant: https://www.home-assistant.io/docs/configuration/packages/
