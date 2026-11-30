<!-- UTKAST — status står som «Foreslått» til du har bestemt deg. Tallene er hentet fra offisielle prissider i november 2026. Sjekk dem igjen før du aksepterer. -->

# ADR-0002: Host API-et på Azure Container Apps

| | |
|---|---|
| **Status** | Foreslått |
| **Dato** | [ÅÅÅÅ-MM-DD] |
| **Beslutningstaker** | Marius |

## Kontekst

API-et kjører som en Docker-container og trenger en vert. Det er en porteføljeapp med svært lite trafikk som skal kjøre i en begrenset periode under jobbsøkingen. Den bør ikke koste noe. Stillingene jeg sikter mot etterspør Azure, Terraform og GitHub Actions.

## Beslutningsdrivere

1. **Kostnad.** Helst 0 kr/mnd ved lav trafikk.
2. **Relevans.** Plattformen bør være den arbeidsgivere i Norge spør etter.
3. **Portabilitet.** Det skal ikke være vanskelig å flytte containeren til en annen sky.
4. **Infrastruktur som kode.** Oppsettet skal kunne beskrives i Terraform.

## Vurderte alternativer

### A. Azure Container Apps (Consumption)

- ✅ Månedlig gratiskvote per abonnement: 180 000 vCPU-sekunder, 360 000 GiB-sekunder og 2 millioner forespørsler
- ✅ Kan skalere til null replikaer når det ikke er trafikk
- ✅ Matcher Azure-kravet i stillingsannonsene. Godt støttet i Terraform og GitHub Actions
- ❌ Kaldstart: første forespørsel etter en pause tar noen sekunder
- ❌ Ny plattform for meg, så jeg må lære den

### B. Google Cloud Run

- ✅ Lignende modell med gratiskvote (240 000 vCPU-sekunder, 450 000 GiB-sekunder og 2 millioner forespørsler per måned)
- ✅ Jeg har begynt å bruke Google Cloud
- ❌ Etterspørres sjeldnere enn Azure i stillingene jeg søker på

### C. Fly.io

- ✅ Enkelt å ta i bruk med Docker
- ❌ Ingen fast gratiskvote for nye kontoer (fjernet i 2024), bare en kort prøveperiode
- ❌ Gir ikke erfaring med plattformen arbeidsgivere spør etter

## Beslutning

[Jeg velger **A**, fordi den kombinerer null driftskostnad ved lav trafikk med direkte relevans for Azure-kravet. Siden API-et er en vanlig container, kan det flyttes til B uten endringer i koden.]

## Konsekvenser

**Positive**
- [ ]

**Negative / det jeg aksepterer**
- Kaldstart ved første besøk. Står som kjent begrensning i README
- [ ]

**Oppfølging**
- [ ] Sett opp et budsjettvarsel i Azure Cost Management
- [ ] Bestem hvor databasen skal ligge (egen ADR), siden den ikke dekkes av Container Apps-kvoten
- [ ] Riv ressursene med `terraform destroy` når jobbsøkingen er over

## AI-rolle

[ ]

## Lenker

- [Azure Container Apps – fakturering](https://learn.microsoft.com/azure/container-apps/billing)
- [Azure Container Apps – priser](https://azure.microsoft.com/pricing/details/container-apps/)
- [Cloud Run – priser](https://cloud.google.com/run/pricing)
- [Fly.io – priser](https://fly.io/docs/about/pricing/)
- [ADR-0001](0001-node-express-for-mvp.md)
