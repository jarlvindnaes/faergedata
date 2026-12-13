# Færgedata – uafhængig monitorering af færger

Dette projekt dokumenterer belægningen på færgeruterne **Kragenæs–Femø**,
**Kragenæs–Askø** og **Kragenæs–Fejø**

Baggrund: Lolland Kommune overvejer at spare afgange væk med henvisning til
"for lidt trafik" — men oplyser samtidig, at man ikke har data for
belægningen. Dette repo opsamler data, så belægning, udsolgte afgange og bookingpres kan dokumenteres.

## Sådan virker det

Alt kører i GitHub Actions; resultatet er en statisk side på GitHub Pages
(`docs/`).

1. **Snapshot hver 2. time** (`.github/workflows/scrape.yml`)
   - `scraper/fetch_snapshot.py` henter den offentlige timetable-API fra
     bookingsystemet (`lolland-ferry.teambooking.dk/api/timetable/days/{dato}`)
     for i dag og 14 dage frem for rute 411 (Femø), 413 (Askø) og 414 (Fejø).
   - Det rå svar gemmes urørt i `data/raw/ÅÅÅÅ-MM/`, og normaliserede rækker
     (ledige biler/passagerer pr. afgang pr. måling) i
     `data/csv/observations-ÅÅÅÅ-MM.csv`.
   - `scraper/build_dataset.py` bygger `docs/data.json` (endelig belægning pr.
     afgang = sidste måling før afsejling, udsolgte afgange, aflysninger) og
     `docs/curves.json` (bookingkurver: hvordan pladserne bliver solgt op mod
     afgang).
2. **AIS-punktlighed** (`.github/workflows/ais.yml`)
   - `scraper/fetch_ais.py` henter dagsfiler fra Søfartsstyrelsens åbne
     AIS-arkiv (`aisdata.ais.dk`) og gemmer kun de tre færgers positioner
     (nedsamplet til hvert 30. sekund) i `data/ais/ais-ÅÅÅÅ-MM-DD.csv`.
     Arkivet udgiver dag D ca. kl. 01 dansk tid på dag D+3, så AIS-data er
     altid omkring tre døgn bagud. Manglende dage (op til 7 dage tilbage)
     hentes automatisk.
   - `scraper/build_punctuality.py` sammenholder faktiske afsejlinger fra AIS
     med de planlagte afgange og skriver `docs/punctuality.json`.
3. **Ekstern takt.** GitHubs egen cron er upålidelig (i december blev
   2-timers-kørslen kun udført ca. 1,7 gange i døgnet). Derfor sender en
   ekstern scheduler (cron-job.org) hver 2. time et `repository_dispatch` med
   `event_type: tick`, som starter begge workflows. GitHub-cron'en er
   bibeholdt som reserve. Ekstra kørsler er ufarlige: de committer kun, når
   der er nye data.
4. **Visning.** `docs/index.html` (dashboard) og `docs/historik.html` læser
   JSON-filerne direkte; der er ingen server eller database.

## Opsætning

Kør lokalt (kræver kun Python 3.9+):

```sh
python scraper/fetch_snapshot.py      # én måling -> data/raw + data/csv
python scraper/build_dataset.py       # -> docs/data.json, docs/curves.json
python scraper/fetch_ais.py           # manglende AIS-dage (eller angiv YYYY-MM-DD)
python scraper/build_punctuality.py   # -> docs/punctuality.json
python -m http.server -d docs 8000    # åbn http://localhost:8000
```

På GitHub:

1. Fork/klon repoet. Under *Settings → Actions → General* skal
   *Workflow permissions* være "Read and write", så workflows kan committe.
2. Under *Settings → Pages*: deploy fra branch `main`, mappe `/docs`.
3. Ekstern trigger (anbefalet, ellers kører GitHub kun sporadisk):
   - Opret et *fine-grained personal access token* på
     <https://github.com/settings/personal-access-tokens/new> med adgang til
     kun dette repo og rettigheden **Contents: Read and write** (det er den,
     `repository_dispatch` kræver). Sæt udløb til fx 1 år.
   - Opret et gratis cronjob på <https://cron-job.org>:
     - URL: `https://api.github.com/repos/<ejer>/faergedata/dispatches`
     - Tidsplan: hver 2. time, minut 7
     - Metode: `POST`, body: `{"event_type":"tick"}`
     - Headers: `Accept: application/vnd.github+json`,
       `Authorization: Bearer <token>`, `Content-Type: application/json`
   - Et vellykket kald svarer `204`. Kørslerne ses under *Actions* med
     hændelsen `repository_dispatch`.
   - Husk at forny tokenet, før det udløber (cron-job.org mailer ved fejl).

Ingen afhængigheder ud over Python 3.9+ (kun standardbiblioteket).

## Noter om data

- Bilkapaciteten pr. rute offentliggøres ikke. Den estimeres som det
  største observerede antal ledige bilpladser og er derfor en **nedre grænse**
  for den reelle kapacitet. Kendes den præcist, kan den sættes i
  `CAR_CAPACITY_OVERRIDE` i `scraper/build_dataset.py`.
- Afgange fjernes fra API'et når de er sejlet; den "endelige" belægning er
  derfor den sidste måling før afgang (maks. 2 timer før).
- Passagerkapacitet (`maxPax`) oplyses direkte af API'et.
- Scriptet kalder API'et ca. 15 gange pr. kørsel med 1 sekunds pause — samme
  belastning som en enkelt bruger, der kigger timetable-siden igennem.

## Metode og redelighed

Alle rå data gemmes urørt i `data/raw/`, og hver commit er tidsstemplet af
GitHub. Enhver kan reproducere og efterprøve tallene. Fejl eller indvendinger
modtages gerne som issues.
