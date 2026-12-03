# Ski Atlas — prototyp

Jednosouborová webová mapa sjezdovek (ČR + okolí) s filtry a plánovačem okruhu.
Stačí otevřít `index.html` v prohlížeči (potřebuje internet — tahá data z veřejných API).

## Co umí
- **Mapa sjezdovek a lanovek** z dlaždic LiftRadar (data OpenSkiData/OpenStreetMap), barvy podle obtížnosti. Při oddálení se kreslí jako **body**, při přiblížení jako **svahy**; načítá se automaticky při posunu i zoomu.
- **Jen sjezdovky** (areály se nekreslí). Při oddálení se každá sjezdovka kreslí jako **cíl/terč**, po přiblížení (zoom ≥ 12) se bod schová a zobrazí se **svah** (linka).
- **Klik na sjezdovku** otevře popup s detailem (obtížnost, délka, lanovky, areál + stav) a odkazy **Web areálu** / **Detail na LiftRadar** (nové okno). U sjezdovky se líně dotáhne i oficiální stav/délka/výška z LiftRadaru.
- **Filtry:** země (Česko / Slovensko / Rakousko / Německo / Polsko / Itálie / Švýcarsko / Slovinsko / Francie / Maďarsko), obtížnost, minimální délka sjezdovky (m), typ lanovky u sjezdovky (sedačka / gondola / vlek / pás), jen areály v provozu.
- **Šipky směru** sjezdovek (přepínač).
- **Plánovač okruhu:** bod (adresa, souřadnice nebo „Moje poloha“) + rádius v km → vypíše sjezdovky v něm. Přes hranice (ČR / AT / DE / SK).
  - Režim **vzdušnou čarou** (okamžitě) nebo **po silnici** (reálná vzdálenost z OSRM).

## Ovládání
1. Otevři `index.html`.
2. Přibli se na hory (krajinu) a klikni **„Načíst sjezdovky“** — nebo nech zapnuté **automatické načítání** při posunu.
   - Sjezdovky se tahají po dlaždicích (zoom 10). Když je pohled moc velký, aplikace vyzve k přiblížení.
3. Filtruj vlevo. Počet vyhovujících je v horní liště.
4. Plánovač: zadej místo/rádius → **„Hledat v okruhu“**.

## Datové zdroje a licence
| Zdroj | Co dává | Poznámka |
|---|---|---|
| [LiftRadar](https://liftradar.eu/api) | dlaždice se sjezdovkami a lanovkami (`tiles.liftradar.eu/ski/v1/10/{x}/{y}.json`) + živý stav areálů (`json/index.json`) | zdarma, bez klíče, CORS `*`; data OpenSkiData, ODbL |
| [OpenSkiData / OpenSkiMap](https://openskidata.org) | seznam všech areálů (`ski_areas.geojson`), státy a stav | ODbL, denní přegenerování |
| [world-atlas](https://github.com/topojson/world-atlas) (Natural Earth 1:50m) | hranice zemí pro filtr země | zdarma; stát se určuje point-in-polygon |
| [Nominatim](https://nominatim.org) | hledání místa podle adresy | prosím ohleduplně, max ~1 dotaz/s |
| [OSRM](http://project-osrm.org) (demo server) | vzdálenost po silnici pro plánovač | zdarma, bez klíče, CORS `*`; demo = ohleduplně, ~1 dotaz/s |
| Esri / OpenTopoMap (dlaždice) | podkladová a terénní mapa | bez klíče; CARTO vyžaduje API klíč, OSM blokuje aplikace bez refereru |

## Známá omezení prototypu
- **Živý stav je za areál, ne za jednotlivou sjezdovku** — per-sjezdovka veřejně dostupný zdroj není.
- Sjezdovky se načítají **po dlaždicích zoomu 10** → u velkého pohledu je potřeba přiblížit.
- Filtr „jen v provozu“ u sjezdovek používá stav areálu, ke kterému sjezdovka patří (vazba z dat).
- U hranic zemí může point-in-polygon vzácně přiřadit špatný stát.

## Možný další krok (produkce)
1. Předpočítat a hostovat si **vlastní dlaždice** ze sjezdovek (OpenSkiData) → rychlé načítání bez limitů.
2. LiftRadar pollovat max 1×/h s `If-None-Match` (ETag).
3. Dopočítat provoz i z **Holidayinfo.cz** pro areály, které LiftRadar nepokrývá (má jich ~150).
