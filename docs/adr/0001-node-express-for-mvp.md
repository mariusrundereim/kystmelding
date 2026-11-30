<!-- UTKAST — fylt inn ut fra det du har bestemt så langt. Kontroller, juster og fyll hullene merket [ ]. -->

# ADR-0001: Bygg MVP-backend i Node.js/Express med TypeScript, port til C#/.NET senere

| | |
|---|---|
| **Status** | Akseptert |
| **Dato** | [ÅÅÅÅ-MM-DD] |
| **Beslutningstaker** | Marius |

## Kontekst

Prosjektet er en fullstack-case med tidsramme på 3 dager. Stillingene jeg sikter mot bruker C#/.NET, React og Azure. Jeg har ikke jobbet med C#/.NET før, men har erfaring med TypeScript og Node. Å lære et nytt språk og rammeverk og samtidig levere en fungerende MVP innen fristen er en reell risiko.

## Beslutningsdrivere

1. **Levere innen tidsrammen.** En ferdig og fungerende MVP er viktigere enn en halvferdig MVP i «riktig» stack.
2. **Relevans.** Løsningen skal vise forståelse for arkitekturen arbeidsgiveren bruker.
3. **Kvalitet.** Innlogging og grunnleggende sikkerhet skal være med i MVP.

## Vurderte alternativer

### A. C#/.NET fra start

- ✅ Direkte match med stillingens stack
- ❌ Ny for meg. Høy risiko for at MVP-en ikke blir ferdig, eller at kvaliteten blir lav
- ❌ Vanskelig å skille mellom «forstår arkitekturen» og «lærer syntaksen» i resultatet

### B. Node.js/Express + TypeScript nå, port til .NET etterpå

- ✅ Produktiv fra første time, så tiden går til arkitektur, auth og tester
- ✅ Porteringen blir en egen, synlig læringshistorie med samme endepunkter og samme tester
- ❌ Matcher ikke stillingens backend-stack i første versjon

### C. [Annet alternativ du vurderte, f.eks. Next.js API routes / serverless-funksjoner]

- ✅ [ ]
- ❌ [ ]

## Beslutning

Jeg velger **B**. Tidsrammen og kvalitetskravet veier tyngst. Med en stack jeg behersker kan jeg bruke tiden på det som overføres mellom språk: lagdeling, datamodell, auth, feilhåndtering og tester.

## Konsekvenser

**Positive**
- MVP-en kan bli ferdig med innlogging og tester innen fristen
- API-kontrakten (endepunkter og typer) blir definert før porteringen

**Negative / det jeg aksepterer**
- Første versjon viser ikke C#/.NET
- Porteringen krever ekstra tid etter MVP

**Oppfølging**
- [ ] Hold domenelogikken fri fra Express-spesifikk kode, så den er enkel å oversette
- [ ] Skriv API-tester som kan kjøres mot både Node- og .NET-versjonen
- [ ] Ny ADR når .NET-porteringen starter

## AI-rolle

[Hva foreslo AI? Hva vurderte du selv?]

## Lenker

- [Stillingsannonsen / relevante krav]
- [ADR-0002](0002-hosting-azure-container-apps.md)
