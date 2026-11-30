<!--
CASE-STUDIE-MAL
Denne fila er både README i repoet og grunnlaget for prosjektsiden på runder.no.
Kommentarer som denne er veiledning — slett dem når seksjonen er fylt ut.
Tekst i [hakeparenteser] er plassholdere.
Tommelfingerregel: en leser med 30 sekunder skal forstå prosjektet fra TL;DR alene.
-->

# [Prosjektnavn]

> [Én setning: hva det er, og for hvem. F.eks. «En webapp som lar [hvem] [gjøre hva] uten [dagens problem].»]

**[Live demo](https://...)** · **[Arkitektur](#3-arkitektur)** · **[Beslutninger (ADR)](docs/adr/)** · **[AI-logg](docs/ai-logg.md)**

`Status: MVP` · `Tidsramme: 3 dager` · `Rolle: Alt — design, frontend, backend, drift`

<!-- Valgfritt: ett skjermbilde eller en kort GIF her. Vis det viktigste flytet, ikke forsiden. -->

---

## TL;DR

| | |
|---|---|
| **Problem** | [Én setning] |
| **Løsning** | [Én setning] |
| **Stack** | TypeScript · Node.js/Express · [Frontend] · PostgreSQL · Docker · Azure Container Apps · Terraform · GitHub Actions |
| **Mest stolt av** | [Én konkret ting — en beslutning, ikke en feature] |

---

## 1. Problemet

<!--
Hvem har problemet, og hva koster det dem i dag?
Vær spesifikk: «vaktledere som må sjekke tre systemer» > «brukere som vil ha oversikt».
Ett kort avsnitt holder.
-->

[Beskriv brukeren, situasjonen og hvorfor dagens løsning ikke holder.]

---

## 2. Rammer og suksesskriterier

<!-- Rammene forklarer valgene dine. Suksesskriteriene skal skrives FØR du bygger — det er poenget. -->

| Ramme | Verdi |
|---|---|
| Tid | 3 dager (timeboxet) |
| Budsjett | 0 kr/mnd i drift — gratiskvoter |
| Domene | Maritimt tema på en generisk kjerne (kjernen skal kunne gjenbrukes til andre domener) |
| Sikkerhet | Innlogging er med i MVP, ikke utsatt |
| Teknisk | Backend i Node/Express + TypeScript nå, med plan for port til C#/.NET |
| [Annet] | [F.eks. universell utforming, personvern, mobil først] |

**Suksesskriterier** — prosjektet er vellykket hvis:

- [ ] [Målbart kriterium, f.eks. «En ny bruker kan registrere seg og fullføre hovedflyten på under 2 minutter»]
- [ ] [F.eks. «Alle API-endepunkter har tester for gyldig og ugyldig input»]
- [ ] [F.eks. «Lighthouse ≥ 90 på ytelse og tilgjengelighet»]
- [ ] [F.eks. «Hele infrastrukturen kan rives og settes opp igjen med én kommando»]

---

## 3. Arkitektur

<!-- GitHub tegner Mermaid-diagrammer automatisk. Hold det på ett nivå: bokser for tjenester, piler for dataflyt. -->

```mermaid
flowchart LR
    U[Bruker / nettleser] --> F[Frontend]
    F -->|REST / JSON| A[API — Node/Express]
    A -->|Auth| AU[(Auth)]
    A --> DB[(PostgreSQL)]
    subgraph Azure Container Apps
        A
    end
    GH[GitHub Actions] -->|build + deploy| A
    TF[Terraform] -.->|provisjonerer| Azure Container Apps
```

| Lag | Teknologi | Hvorfor |
|---|---|---|
| Frontend | [ ] | [Kort begrunnelse eller lenke til ADR] |
| API | Node.js + Express + TypeScript | [ADR-0001](docs/adr/0001-node-express-for-mvp.md) |
| Database | PostgreSQL ([leverandør]) | [ ] |
| Auth | [ ] | [ ] |
| Hosting | Azure Container Apps | [ADR-0002](docs/adr/0002-hosting-azure-container-apps.md) |
| Infrastruktur som kode | Terraform | [ ] |
| CI/CD | GitHub Actions | [ ] |

**Mappestruktur — kort forklart**

```
[lim inn en forenklet tre-visning, maks 15 linjer, og forklar ett prinsipp, f.eks. hvordan
domenekjernen holdes adskilt fra det maritime laget]
```

---

## 4. Viktige beslutninger

<!-- 2–4 beslutninger holder. Hver har en egen ADR med alternativer og konsekvenser. Her står bare sammendraget. -->

| # | Beslutning | Forkastet alternativ | Hovedgrunn |
|---|---|---|---|
| [0001](docs/adr/0001-node-express-for-mvp.md) | Node/Express + TS for MVP | C#/.NET fra start | [ ] |
| [0002](docs/adr/0002-hosting-azure-container-apps.md) | Azure Container Apps | Fly.io, Google Cloud Run | [ ] |
| [0003]() | [ ] | [ ] | [ ] |

---

## 5. Slik jobbet jeg med AI

<!--
Dette er seksjonen tech leads leser for å forstå prosessen din.
Mål: vis at DU styrte, vurderte og tok beslutningene. Ikke publiser rå samtalelogger.
Fyll docs/ai-logg.md fortløpende mens du jobber — da skriver denne seksjonen seg nesten selv.
-->

**Oppsett**

- Verktøy: [Claude Code i VS Code, modell, evt. andre]
- Prosjektkontekst: [`CLAUDE.md`](CLAUDE.md) med konvensjoner og arkitekturregler
- Egne skills: [frontend-dev-defaults, frontend-code-review — lenke hvis du deler dem]
- Arbeidsflyt: [f.eks. «Plan → jeg godkjenner/justerer planen → implementering i små steg → review mot skill → manuell test»]

**Arbeidsdeling**

| Oppgave | AI | Meg |
|---|---|---|
| Arkitektur og datamodell | Foreslo alternativer | Valgte, skrev ADR |
| Boilerplate / oppsett | Genererte | Gjennomgikk |
| Forretningslogikk | [ ] | [ ] |
| Tester | [ ] | [ ] |
| UI/UX-design | [ ] | [ ] |
| Sikkerhet / auth | [ ] | [ ] |

**Tre øyeblikk der AI tok feil**

<!-- Det sterkeste signalet i hele case-studien. Hent dem fra ai-loggen. Format: hva du ba om → hva som var galt → hvordan du oppdaget det → hva du endret. -->

1. **[Kort tittel]** — [Hva jeg ba om] → [hva som var feil/svakt] → [hvordan jeg oppdaget det] → [hva jeg gjorde i stedet].
2. **[ ]** — [ ]
3. **[ ]** — [ ]

**Hva jeg bevisst holdt manuelt — og hvorfor**

- [F.eks. «Auth-konfigurasjon og hemmeligheter: skrevet og verifisert for hånd fordi feil her har konsekvenser utenfor appen»]

**Tall** <!-- Valgfritt. Tall alene sier lite — sett dem i kontekst. -->

| | |
|---|---|
| Omtrentlig AI-kostnad totalt | [kr / $] |
| AI-forslag forkastet eller vesentlig omskrevet | [antall] |
| Commits totalt / med AI-bistand | [x / y] |

---

## 6. Kvalitet og evaluering

<!-- Uten ekte brukere: bruk tekniske tall. Vis før → etter der du kan. -->

| Mål | Før | Etter | Hvordan målt |
|---|---|---|---|
| Tester | [ ] | [antall, dekning] | [Vitest/Jest/Supertest] |
| Lighthouse ytelse / tilgjengelighet | [ ] | [ ] | [mobil, Lighthouse] |
| Responstid API (median) | [ ] | [ ] | [verktøy] |
| Driftskostnad | [ ] | 0 kr/mnd | [Azure Cost Management] |
| [Brukertest, n = ] | [ ] | [ ] | [3–5 personer, oppgavebasert] |

**Kjente begrensninger:** [f.eks. kaldstart ved første forespørsel fordi appen skalerer til null — bevisst valg, se ADR-0002]

---

## 7. Én ting som ikke fungerte

<!-- Vis en svak første versjon, hva du endret og resultatet. Dette er iterasjon gjort synlig. -->

**Første versjon:** [ ]
**Problemet:** [ ]
**Endringen:** [ ]
**Resultat:** [ ]

---

## 8. Resultat og veien videre

**Hva jeg leverte:** [Kort — lenk til demo]

**Hva jeg lærte:** [1–2 punkter, konkrete]

**Neste steg med mer tid:**

- [ ] Port API-et til C#/.NET og sammenlign — [samme endepunkter, samme tester]
- [ ] [ ]

---

## Kjør lokalt

```bash
git clone [repo-url]
cd [mappe]
cp .env.example .env    # fyll inn verdier
docker compose up
```

Åpne `http://localhost:[port]`. Testbruker: se `.env.example`.

---

**Marius** — fullstack-utvikler og grafisk designer · [runder.no](https://runder.no) · [e-post] · [LinkedIn]
