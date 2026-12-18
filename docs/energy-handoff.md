# Handoff: Spabad energi & elprisarkiv

## Mål
- Beräkna energi för spabadets värmare (effekt + ackumulerad kWh + 15-minutersutfall).
- Bygga ett långsiktigt pris- och kostnadsarkiv i MySQL/MariaDB på Linux-värden (inte bara HA recorder/LTS eller InfluxDB).
- Exponera data och omräkning via en lätt Python-webbserver (FastAPI/Flask) på LAN/bakom reverse proxy.

## Kända entiteter & miljö
- HA-entitet för värmare: `water_heater.spa_sniffer_spabad_varmelage_och_bortemperatur`
- HA körs i VM på Linux-värd (VirtualBox VDI); extern MySQL/MariaDB finns på servern.
- InfluxDB används parallellt för tidsseriegrafer, men MySQL ska vara källa till sanning för ekonomi.

## Beslut & krav
- Ha både effektsensor (`W`), ackumulerad energisensor (`kWh`, Riemann `integration`) och `utility_meter` per 15 min (`cron: "*/15 * * * *"`).
- Separera ingest-skript (cron/systemd-timer) från webbservern.
- Använd `UNIQUE KEY` + `INSERT ... ON DUPLICATE KEY UPDATE` för kvartspriser/energi.

## Nästa steg
1. Skapa SQL-schema/migration för `energy_quarters`.
2. Skriv Python-ingest mot HA REST API.
3. Sätt upp FastAPI-tjänst + `systemd`-unit med `/api/summary` och `/api/quarters`.
