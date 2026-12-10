# JDD kunnskapsdatabase – prototype

Kjørbar demo for studentprosjektet i IS-219 (UiA) for JDD Utstyr. Den viser hvordan
kundeservice-e-poster blir til **anonymiserte, godkjente artikler** i en kunnskapsdatabase,
som kundesenteret kan søke i og en chatbot kan svare ut fra.

> **All data er oppdiktet.** Produkter, kunder, e-poster og SKU-er (`DEMO-001` …) finnes ikke.
> Ingen ekte kundedata skal inn i systemet.

## Oppstart

Prototypen kjører i Docker. Da trenger du ikke installere Python, PostgreSQL eller noe annet,
bare Docker (og git hvis du vil hente koden med `git clone`). Trinnene under går fra en maskin
uten noe installert til en kjørende demo.

### 1. Installer Docker (første gang)

Hopp over dette steget hvis `docker compose version` allerede virker i terminalen.

**macOS og Windows:** Installer Docker Desktop. Det er gratis for utdanning og personlig bruk.

1. Last ned Docker Desktop fra https://www.docker.com/products/docker-desktop/.
   - **Mac:** velg riktig brikke. Sjekk under Apple-menyen → *Om denne Macen*: «Apple M1/M2/M3/M4» betyr
     *Apple Silicon*, «Intel» betyr *Intel chip*.
   - **Windows:** velg *Windows – AMD64* (de fleste PC-er). La «Use WSL 2» være huket av under
     installasjonen.
2. Installer:
   - **Mac:** åpne `.dmg`-filen og dra Docker-ikonet over i *Programmer*.
   - **Windows:** kjør installasjonsfilen og start PC-en på nytt når du blir bedt om det.
     Ber Windows deg oppdatere WSL, åpne PowerShell og kjør `wsl --update`.
3. Start Docker Desktop fra *Programmer* (Mac) eller Start-menyen (Windows). Godta vilkårene.
   Innlogging kan hoppes over (*Skip*).
4. Vent til Docker Desktop sier at den kjører (hvalen i menylinjen eller oppgavelinjen slutter å
   bevege seg).

**Linux:** Installer Docker Engine med Compose-tillegget etter oppskriften for din distribusjon på
https://docs.docker.com/engine/install/. (Docker Desktop for Linux går også.)

Sjekk at alt virker. Åpne en terminal (Mac: *Terminal*, Windows: *PowerShell*) og kjør:

```sh
docker --version
docker compose version
```

Begge skal skrive ut et versjonsnummer. Får du en feil som «Cannot connect to the Docker daemon»,
er Docker Desktop ikke startet ennå.

> **Docker Desktop må være startet** hver gang du skal kjøre prototypen. Den bruker ca. 4 GB
> minne, så lukk gjerne tunge programmer først.

### 2. Hent koden

Koden ligger på https://github.com/MGumpen/jdd. Velg ett av alternativene.

**Med git (anbefalt):**

```sh
git clone https://github.com/MGumpen/jdd.git
cd jdd
```

Har du ikke git? Sjekk med `git --version`.
- **Mac:** kjører du `git --version` uten git, spør macOS om å installere «utviklerverktøy for
  kommandolinjen». Trykk *Installer* og kjør `git clone` på nytt etterpå.
- **Windows:** last ned og installer Git fra https://git-scm.com/downloads/win (standardvalgene
  holder). Lukk og åpne PowerShell på nytt etterpå.
- **Linux:** installer pakken `git`, f.eks. `sudo apt install git`.

**Uten git:** Gå til https://github.com/MGumpen/jdd, trykk den grønne knappen **Code** →
**Download ZIP**, og pakk ut filen. Mappen heter da `jdd-main`. Gå inn i den i terminalen, f.eks.
`cd Downloads/jdd-main`.

Senere oppdateringer henter du med `git pull` i prosjektmappen (bare med git). Kjør deretter
`docker compose up --build` på nytt.

### 3. Start prototypen

Sørg for at Docker Desktop kjører. Stå i prosjektmappen (den du kom til med `cd` over, der denne
filen ligger) og kjør:

```sh
cp .env.example .env               # 1. innstillinger (kan brukes uendret)
docker compose up --build          # 2. starter alle tjenestene
docker compose run --rm seed       # 3. i et nytt terminalvindu: sender 10 testeposter
```

Første gang tar steg 2 noen minutter, fordi Docker laster ned og bygger alt som trengs. Neste gang
går det på sekunder. Tjenestene er klare når loggen slutter å rulle og du ser
`Application startup complete`. La dette terminalvinduet stå åpent, og åpne et nytt (i samme
mappe) for steg 3.

På Windows virker kommandoene i PowerShell. Bruker du den gamle ledeteksten (`cmd`), skriv
`copy .env.example .env` i stedet for `cp`.

Åpne deretter:

| Adresse | Hva |
|---|---|
| http://localhost:8080 | Nettsiden: Dataflyt, Godkjenning, Kunnskapsbase og Chatbot |
| http://localhost:8025 | Mailpit, test-innboksen som etterligner kundesenterets e-post |
| http://localhost:8081 | Adminer, som viser tabellene direkte (system *PostgreSQL*, server `db`, bruker/passord/database `jdd`) |
| http://localhost:8000/docs | Automatisk API-dokumentasjon (FastAPI) |

Stopp med `Ctrl+C` eller `docker compose down`. `docker compose down -v` sletter også
databasen, slik at den bygges på nytt fra `db/init.sql` og `db/seed.sql` neste gang.

> **Har du kjørt en eldre versjon før?** Skjemaet har fått nye kolonner (utdatert-status og
> kilde) og en ny tabell (`article_versions`, tidligere versjoner av artiklene). Kjør
> `docker compose down -v` én gang, og deretter `docker compose up --build`.

### KI-modus eller regelmodus

Prototypen virker **uten API-nøkkel** (regelmodus). Da brukes regulære uttrykk og enkle regler.
Setter du `ANTHROPIC_API_KEY` i `.env` og starter på nytt (`docker compose up -d`), brukes
Claude (`LLM_MODEL`, standard `claude-sonnet-5`) til:

- en ekstra anonymiseringsrunde etter reglene (modellen ser aldri rå tekst),
- uttrekk av produkt, problem og løsning, og
- chatbot-svar formulert ut fra artiklene. Modellen oppgir hvilke artikler den brukte, og bare
  de vises som kilde. Finner den ikke svaret, vises ingen kilder.

Hvis et KI-kall feiler, brukes regelmodus automatisk, og det står i hendelsesloggen.
Merket øverst til høyre på nettsiden viser hvilken modus som er aktiv.

## Slik virker det

```mermaid
flowchart LR
  S[seed-skript] -->|SMTP| M[mailpit<br/>test-innboks]
  M -->|REST-polling| W[api: ingest-worker]
  W --> DB[(postgres)]
  API[api: FastAPI] --> DB
  UI[web: nginx + HTML/JS] --> API
  AD[adminer] --> DB
```

Workeren sjekker innboksen hvert 10. sekund (`POLL_INTERVAL_SECONDS`) og kjører hver ny
e-post gjennom fem steg. Hvert steg skriver en rad i `pipeline_events`, som vises i Dataflyt-fanen:

1. **Mottatt.** E-posten hentes fra Mailpit. Meldinger som allerede er behandlet, hoppes over.
2. **Anonymisert.** Navn i hilsen og signatur, e-post, telefon, ordrenummer, adresse,
   registreringsnummer, fødselsnummer og kontonummer erstattes med `[NAVN]`, `[E-POST]`,
   `[TELEFON]`, `[ORDRE]`, `[ADRESSE]`, `[REGNR]`, `[FØDSELSNR]` og `[KONTONR]`.
   Dette skjer *før* noe lagres; rå e-post lagres aldri. Teknisk informasjon skal stå urørt:
   postnummer fjernes bare i en adresse (så «2018 Toyota Hilux» og «9600 Lumen» blir stående),
   og et 8-sifret tall etter «varenummer» regnes ikke som telefonnummer.
3. **Uttrekk.** Produkt (SKU eller produktnavn), problem og løsning.
4. **Duplikatsjekk.** `pg_trgm` sammenligner problemet med artikler for samme produkt
   (eller alle artikler, hvis produktet ikke ble gjenkjent). Er likheten minst
   `DUPLICATE_THRESHOLD` (0,4), foreslås en **oppdatering** av den artikkelen. Ellers
   foreslås en **ny** artikkel.
5. **Forslag.** Lagres som «venter». Ingenting skrives til `knowledge_articles` før en ansatt
   godkjenner. Ved godkjenning av en oppdatering lagres den gamle teksten i `article_versions`,
   og artikkelens versjonsnummer øker.

Etter hver godkjenning kjøres duplikatsjekken **på nytt for alle andre ventende forslag**. Kommer
to e-poster om samme problem, blir den andre da en oppdatering av artikkelen den første ble til,
i stedet for en dublett. Mens forslagene venter, viser *Godkjenning* «Lignende forslag venter».
Mener den ansatte at et treff er feil, kan forslaget godkjennes med **Lag ny artikkel i stedet**.

### Brukerhistoriene fra oppgave 4

| # | Brukerhistorie | Slik vises det i prototypen |
|---|---|---|
| 1 | Gode svar fanges opp automatisk fra e-posten | Workeren henter e-post fra Mailpit (i drift: Outlook via Microsoft Graph) |
| 2 | Søk med vanlige ord eller produktnavn, også med skrivefeil | *Kunnskapsbase*: trigram-søk, f.eks. «flimer lysbjelk» finner «Lysbjelke flimrer ved motorstart» |
| 3 | Se kilde og dato på hvert svar | Hver artikkel viser status, hvem som godkjente, dato, hvilke e-poster den bygger på (lenke til den anonymiserte e-posten) og tidligere versjoner. Chatboten viser kilde og dato under svaret (kunden ser «godkjent av kundesenteret», ikke navnet på den ansatte) |
| 4 | Godkjenne med ett klikk og redigere før publisering | *Godkjenning*: redigerbart forslag og én knapp |
| 5 | Merke utdatert informasjon | *Kunnskapsbase*: **Merk som utdatert** med begrunnelse. Artikkelen vises med advarsel, og chatboten slutter å bruke den. Kan gjenopprettes. En ny godkjent oppdatering gjør den aktiv igjen |
| 6 | Like svar oppdages | Duplikatsjekken foreslår **oppdatering** i stedet for ny artikkel, viser lignende ventende forslag og sjekker dem på nytt etter hver godkjenning |
| 7 | Kundedata anonymiseres | Anonymisering før lagring. I drift må data lagres i EU/EØS |

### API

Full dokumentasjon på http://localhost:8000/docs. De viktigste endepunktene:

| Metode | Sti | Hva |
|---|---|---|
| GET | `/api/proposals?status=pending` | Forslag som venter |
| GET | `/api/proposals/{id}` | Ett forslag med e-post, hendelseslogg og `similar_pending` (lignende ventende forslag) |
| POST | `/api/proposals/{id}/approve` · `/reject` | Godkjenn eller avvis. `as_new: true` lager ny artikkel i stedet for oppdatering |
| GET | `/api/articles?q=&product=` | Søk. Hver artikkel har `status`, `sources` (kilder) og `previous_versions` |
| GET | `/api/articles/{id}` | Én artikkel med kilder og tidligere versjoner |
| POST | `/api/articles/{id}/outdated` | Merk som utdatert. Body: `reviewer`, `reason` |
| POST | `/api/articles/{id}/restore` | Gjenopprett som aktiv. Body: `reviewer` |
| POST | `/api/chat` | Chatbot. Bruker bare aktive artikler |
| GET | `/api/events`, `/api/stats` | Dataflyt og tellere |
| POST | `/api/demo/reset` | Nullstill demoen |

| Mappe | Innhold |
|---|---|
| `db/` | `init.sql` (skjema) og `seed.sql` (10 produkter og 3 godkjente startartikler) |
| `api/app/` | `main.py` (ruter), `worker.py` (pipelinen), `anonymize.py`, `extract.py`, `duplicates.py`, `search.py`, `chat.py`, `review.py` (godkjenning) |
| `api/tests/` | Tester for anonymisering, duplikatsjekk og godkjenning/utdatert/kilde (`test_review.py`) |
| `web/` | Nettsiden: `index.html`, `app.js`, `style.css` (ingen byggesteg) |
| `seed/` | `send_emails.py` og 10 oppdiktede e-posttråder i `emails/` |

## Tester

```sh
docker compose run --rm api pytest            # alle testene
docker compose run --rm api pytest -k pii -v  # bare personvern-testene
```

Testene sjekker blant annet at **ingen navn, e-postadresser, telefonnumre eller ordrenumre fra
testdataene** finnes etter anonymiseringen. Hver testepost har en liste `test_pii` med
opplysningene som skal bort. `test_no_pii_in_database` sjekker hele databasen, så kjør den
etter `seed`. Uten data hoppes den over.

`test_review.py` tester godkjenning, kilder og utdatert-merking mot databasen, men i en
transaksjon som rulles tilbake, så demo-dataene ikke endres.

> Bruk et ansattnavn som **ikke** finnes i testdataene når du godkjenner (f.eks. «Siri»).
> Personvern-testen leter etter de oppdiktede kundenavnene i hele databasen, også i
> hendelsesloggen der godkjennerens navn står. Skriver du for eksempel «Kari», som også er
> et kundenavn i testdataene, vil testen feile.

## Demo-manus (5 minutter)

Forberedelse: `docker compose up --build`, åpne http://localhost:8080 og trykk **Nullstill demo**.
Ha Mailpit (http://localhost:8025) og Adminer (http://localhost:8081) klare i egne faner.

**1. Problemet (30 s).** Hos JDD blir løsninger liggende i e-poster og kommer ikke inn i
kunnskapsdatabasen. Kunnskap forsvinner når erfarne folk slutter. Vis de **3 artiklene** i
*Kunnskapsbase*: det er alt databasen vet i dag.

**2. E-poster kommer inn (1 min).** Kjør `docker compose run --rm seed`. Vis e-postene i
Mailpit: de inneholder oppdiktede navn, telefonnumre og ordrenumre. Bytt til *Dataflyt*. Innen
et par sekunder vises hendelsene steg for steg med farger: Mottatt → Anonymisert → Uttrekk →
Duplikatsjekk → Forslag.

**3. Personvern (1 min).** Åpne *Godkjenning* og et forslag. Til venstre ser du e-posten slik
den er lagret: `[NAVN]`, `[TELEFON]`, `[ORDRE]` og `[ADRESSE]` i stedet for personopplysninger.
Vis gjerne tabellen `email_items` i Adminer: rå e-post finnes ikke i databasen.

**4. Godkjenning og duplikatsjekk (1 min 30 s).** Skriv inn navnet ditt. Åpne «Lysbjelke
flimrer ved motorstart», som er merket **Oppdatering** med høy likhetsprosent. Vis den
eksisterende artikkelen til høyre, rediger løsningen litt og trykk **Godkjenn**. Artikkelen går
til versjon 2. Åpne deretter «Blinklyset blinker for fort», der produktet ikke ble gjenkjent.
Godkjenn den som ny artikkel. Avvis ett forslag med en begrunnelse. Vis i *Dataflyt* at alt er
logget med navn.

**5. Bruk av kunnskapen (1 min).** *Kunnskapsbase*: søk etter «flimer» (med skrivefeil) og åpne
artikkelen. Vis versjon 2, hvem som godkjente, datoen og **Kilde**: e-posten den bygger på.
Under **Tidligere versjoner** ligger versjon 1, så ingen kunnskap er tapt.
Klikk på e-posten for å se den anonymiserte teksten. *Chatbot*: spør «Hvorfor flimrer lysbjelken
når jeg starter bilen?». Svaret viser artikkelen og når kundesenteret godkjente den. Spør så om noe som
ikke finnes (f.eks. «Hva koster frakt?»); chatboten sier fra i stedet for å finne på et svar.

**6. Utdatert informasjon (30 s, valgfritt).** I *Kunnskapsbase*: åpne «Arbeidslys dugger
innvendig», trykk **Merk som utdatert** og skriv en begrunnelse. Artikkelen merkes rødt. Spør
chatboten «Det er dugg inne i arbeidslyset»: den bruker ikke lenger det gamle svaret.

**Avslutning.** Ingenting kommer inn i databasen uten at en ansatt har godkjent det, og
personopplysninger fjernes før noe lagres. Trykk **Nullstill demo** for å kjøre demoen på nytt.

## Begrensninger

- Prototypen er ikke koblet til JDDs ekte e-post, Multicase eller Shopify.
- Ingen innlogging. Ansattnavnet skrives inn i nettleseren og lagres der.
- Alle ansatte kan merke artikler som utdatert. I drift bør det være en ansvarlig per
  produktområde, slik tjenesteplanen beskriver.
- Utdatert-merket gjelder hele artikkelen. Tidligere versjoner lagres og kan leses, men kan
  ikke gjenopprettes med ett klikk.
- Regelbasert anonymisering fanger navn i hilsen og signatur, men ikke et navn midt i en
  setning («Det er Per Hansen her») eller et postnummer som står alene midt i en setning.
  KI-modus gir en ekstra vask, men en ansatt må alltid lese forslaget før godkjenning.
- Regelmodus kopierer kundens og kundeservicens formuleringer. I KI-modus skrives problem og
  løsning mer generelt.
