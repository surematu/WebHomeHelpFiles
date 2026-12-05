# CLAUDE.md – WebHomeHelpFiles

Home Assistant-blueprints, packages, dashbord-eksempler og Shelly-script for WebHome-anlegg.
Brukere installerer blueprintene via `source_url` (rå fil på `main`), så det som merges til `main` går ut til anleggene.

**Les `README.md` først.** Den inneholder de bindende reglene for versjonering, kodestil og README-struktur. Denne filen oppsummerer og supplerer.

## Struktur

| Mappe | Innhold |
|---|---|
| `blueprints/automation/` | Automasjons-blueprints (én per funksjon) |
| `blueprints/scripts/` | Script-blueprints, bl.a. `varsel_pushover.yaml` (felles Pushover-varsling) |
| `packages/` | HA-packages som lager hjelpere/sensorer blueprintene trenger, eller eksempler |
| `dashboards/` | Dashbord-eksempler (YAML) |
| `shelly/` | Shelly-script (JavaScript) |
| `README_<navn>.md` | Detaljert dokumentasjon per automasjon, i roten |

## Språk

- Dokumentasjon, beskrivelser, varseltekster og commit-meldinger: **norsk (bokmål)**.
- Skriv §1–9 i README-ene for brukere uten teknisk bakgrunn: korte setninger, ingen sjargong.

## Versjonering (alltid ved endring)

- **Blueprints:** `Blueprint versjon: ÅÅÅÅ.MM.NN` i `description`. Ny måned → `NN = 00`, samme måned → øk med 1. Se README.md.
- **Packages og dashbord:** samme format i kommentaren `# Versjon: ÅÅÅÅ.MM.NN`.
- **Shelly-script:** `V1.x` i tittelkommentaren + ny linje i `Changelog:` med dato (DD.MM.ÅÅÅÅ).
- Bruk dagens dato (sjekk med `date`).

## Kodestil for blueprints

- Mange små steg med navngitte `variables:` (én ting per variabel), så alt er synlig i trace. Se README.md og `varsel_enhet.yaml`.
- Varsling går via `script.varsel_pushover_send_melding_webhome` med inputene `pushover_destination`, `pushover_priority`, `pushover_ttl_hours` (timer, regnes om til sekunder), og "Send varsel ved manuell kjøring". Varsling-seksjonen er sammenslått (collapsed) som standard.
- Debug-varsler er AV som standard.
- `source_url` skal peke på `https://github.com/surematu/WebHomeHelpFiles/blob/main/...`.
- Behold `homeassistant.min_version` med mindre ny funksjonalitet krever høyere.
- Endrer du hardkodede entity-navn i en blueprint, oppdater tilhørende package og dashbord-eksempel også.

## Dokumentasjon (alltid ved endring)

- Når en blueprint endres: sjekk og oppdater `README_<navn>.md` (fast struktur §1–11, se README.md).
- `§1 Formål` skal stemme med sammendraget i `README.md`.
- Ny blueprint → ny `README_<navn>.md` + ny seksjon i `README.md`.

## Validering

Home Assistant kan ikke nås fra skyøkter. Sjekk i det minste at all YAML kan parses:

```bash
python3 - <<'EOF'
import yaml, glob
class L(yaml.SafeLoader): pass
for t in ("!input","!secret","!include","!include_dir_named","!include_dir_merge_named","!include_dir_list","!include_dir_merge_list"):
    L.add_constructor(t, lambda l, n: l.construct_scalar(n))
files = glob.glob("blueprints/**/*.yaml", recursive=True) + glob.glob("packages/*.yaml") + glob.glob("dashboards/*.yaml")
bad = 0
for f in sorted(files):
    try: yaml.load(open(f, encoding="utf-8"), Loader=L)
    except Exception as e: bad += 1; print("FEIL", f, e)
print("Feil:", bad)
EOF
```

Jinja-templates og entity-navn kan ikke testes her. Les dem nøye, og si fra til brukeren hva som bør testes i HA.

## Git

- Commit-melding: `<navn> ÅÅÅÅ.MM.NN: <hva som er endret>`, f.eks. `webhome_watchdog 2026.11.02: ventetid etter oppstart`.
- Én logisk endring per commit. Jobb på egen branch og lag PR mot `main`.
