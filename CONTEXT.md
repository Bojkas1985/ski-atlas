# Ski Atlas — kontext projektu (handoff)

> Aktualizováno 4. 12. 2026. Slouží k přesunu do nového vlákna.

## 1. Co stavíme

Webová aplikace **Ski Atlas** — mapa sjezdovek v Evropě (start ČR + okolí).
- Filtry: obtížnost, minimální délka, typ lanovky, země, jen v provozu
- Plánovač okruhu: z bodu (adresa/souřadnice/GPS) + rádius km, režim **vzdušnou čarou** nebo **po silnici** (OSRM)
- Markery (body) při oddálení, linie sjezdovek při přiblížení
- Popup: **areál první**, pod ním **název sjezdovky**, obtížnost, délka, lanovky, země, odkaz na web areálu + LiftRadar detail
- Žádné webkamery (nejsou v API)

## 2. Architektura a datové zdroje

| Zdroj | Co dává | Poznámka |
|---|---|---|
| **LiftRadar tiles** | geometrie sjezdovek + lanovek | `https://tiles.liftradar.eu/ski/v1/10/{x}/{y}.json`, CORS * |
| **LiftRadar index** | seznam resortů + živý stav | `https://liftradar.eu/json/index.json` |
| **LiftRadar details** | per-sjezdovka status/délka/výška | `https://liftradar.eu/json/{country}/{id}.details.json` |
| **OpenSkiData (OSM)** | areály, weby | `https://tiles.openskimap.org/geojson/ski_areas.geojson`, ODbL |
| **OSRM** | vzdálenost po silnici | `https://router.project-osrm.org/table/v1/driving/...` |
| **Nominatim** | geokódování místa | rate limit ~1/s |
| **world-atlas** | hranice zemí (point-in-polygon) | `countries-50m.json` |

**Mapové podklady:** Esri Topo (výchozí), OpenTopoMap, Esri Imagery, OSM.
**Obtížnosti:** novice=zelená, easy=modrá, intermediate=červená, advanced=černá, expert=černá+, freeride=oranžová.

## 3. Kde jsme teď

### ✅ Prototyp (hotový, funkční)
- **Soubor:** `C:\Ivica\aa VibeCoding\Ski Atlas\index.html` (jeden soubor, HTML+JS)
- **Repo:** https://github.com/Bojkas1985/ski-atlas (private, branch `main`)
- **GitHub Pages:** https://bojkas1985.github.io/ski-atlas/
- Design: **Alpine Clean** (světlý, Inter, karty, čipy, přepínače)
- Poslední commit: `82a515d` — resort name first v popupu i výsledcích

### ✅ Server (Oracle Cloud) — HOTOVÝ A FUNKČNÍ
- **Instance:** `instance-20261204-1004`, Oracle Linux 9.8, eu-frankfurt-1
- **Public IP:** `92.6.179.14` (ephemeral — při stop/start se může změnit!)
- **Uživatel:** `opc` (sudo bez hesla)
- **SSH klíč:** `ssh-key-2026-12-04.key` v projektu (`.gitignore`!)
- **Shape:** VM.Standard.E2.1.Micro, 2 CPU, **945 MB RAM** + **2,5 GB swap** (`/swapfile`, v fstab)
- **Web:** `http://92.6.179.14/` → zobrazuje Ski Atlas ✅

**Nainstalováno:**
| Služba | Verze | Stav |
|---|---|---|
| Nginx | 1.20.1 | active, root `/var/www/skiatlas` |
| PHP | 8.0.30 (fpm) | active |
| MariaDB | 10.5.29 | active |

**Firewall:** `firewall-cmd` → services `http https ssh` (permanent)
**Oracle Security List:** Ingress 0.0.0.0/0 TCP 80 otevřen

**Databáze:**
- DB `skiatlas` (utf8mb4_unicode_ci), uživatel `skiatlas`@localhost
- **Přihlašovací údaje:** `.db-credentials.txt` v projektu (gitignored) — obsahuje DB_PASS
- Ověřeno: připojení funguje

**Soubory na serveru:**
- `/var/www/skiatlas/index.html` — prototyp
- `/var/www/skiatlas/info.php` — phpinfo (⚠️ před produkcí smazat!)

## 4. DŮLEŽITÉ — jak nasazovat na server (gotchy)

- ⚠️ **SELinux:** soubory nahrané přes `scp` do `/tmp` a pak `mv` mají špatný kontext → **403**. Po každém nasazení spustit:
  ```
  sudo restorecon -Rv /var/www/skiatlas
  ```
  Nebo nahrávat rovnou do `/var/www/skiatlas` a pak `restorecon`.
- ⚠️ **Plný `dnf update` na malé instanci** → OOM, server zamrzl. **Vynechat!** Instalovat jen jednotlivé balíčky.
- ⚠️ **Swap je nutný** (už vytvořen) — bez něj instalace shodí server.
- ⚠️ Oracle webhosting/MCP **nepodporuje** — jedeme přes lokální `ssh` z Windows (shell tool).
- ⚠️ **SSH handshake timeout** = server přetížený (ne síť). Vyřešeno swapem.
- ⚠️ `gh` CLI po instalaci není v PATH → restart Powershellu.
- ⚠️ PHP 8.0 je default v Oracle Linux 9 (novější by chtěl Remi repo).

## 5. Hosting — rozhodnutí

- **GitHub Pages** = statický prototyp (zdarma, běží)
- **Oracle Cloud Free Tier** = VPS pro PHP+MySQL (zdarma, ale vypíná/limitovaný)
- **Váš Hosting Lite** = 22 Kč/měs, ale **bez MCP** → zamítnuto
- **Hetzner CX22** (~100 Kč/měs) = spolehlivá alternativa
- **Doména:** `skiatlas.cz`/`.eu` obsazené; `ski-atlas.eu` volná (bez pomlčky nemožné). Alternativy: PisteScope, SjezdoMat, Svahoskop, Lyžomat.
- **HTTPS** jen s doménou (Let's Encrypt/certbot, zdarma). Na holé IP jen HTTP.

## 6. Další kroky

1. **Databázové schéma** — tabulky `resorts`, `slopes`, `areas`, `status` (utf8mb4)
2. **PHP backend** (`/var/www/skiatlas/api/`):
   - `config.php` (načte `.db-credentials` / config.local.php)
   - endpointy: seznam resortů, sjezdovek, živý stav
   - POST filter / plánovač (volitelně OSRM proxy)
3. **Cron** — denní update z LiftRadaru/OpenSkiData do DB
4. **Přepnout prototyp** aby tahal data z vlastního API místo přímo z LiftRadaru
5. **Doména + HTTPS** (certbot)
6. **Holidayinfo.cz scraping** (~150 CZ areálů) pro lepší česká data

## 7. Poznámky k datům

- OSM/LiftRadar data jsou **neúplná** (např. Kouty nad Desnou: 7 sjezdovek reálně, 2 v datech; špatná obtížnost/délka). V PHP fázi nahradit z **Holidayinfo.cz** a webů resortů.
- **Live status per-sjezdovka neexistuje** veřejně — jen per-resort (LiftRadar ~42 CZ, Holidayinfo ~150 CZ).
- `ceskesjezdovky.cz` zamítnuto (anti-bot).
- **Monetizace:** bannery ne; spíš dobrovolné příspěvky / affiliate skipasy / B2B embed. Reálně hlavně portfolio.

## 8. Pravidla (z CLAUDE.md)

- **Nic neměnit/nerestartovat bez výslovného potvrzení** (platí i pro server).
- **Commit/push jen po explicitním schválení.**
- Před PR → `/document-pr`.

## 9. Užitečné příkazy

```powershell
# SSH na server
$key = "C:\Ivica\aa VibeCoding\Ski Atlas\ssh-key-2026-12-04.key"
$ssh = @("-i",$key,"-o","StrictHostKeyChecking=accept-new","-o","ConnectTimeout=20","opc@92.6.179.14")
ssh @ssh "<prikaz>"

# Upload souboru na web
scp -i $key -o StrictHostKeyChecking=accept-new "soubor" opc@92.6.179.14:/tmp/x
ssh @ssh "sudo mv /tmp/x /var/www/skiatlas/; sudo chown nginx:nginx /var/www/skiatlas/x; sudo restorecon -Rv /var/www/skiatlas"

# Test z internetu
(Invoke-WebRequest -Uri "http://92.6.179.14/" -UseBasicParsing).StatusCode
```
