---
title: Iterationsrapport – vecka 10
---
## Reflektion

Vecka 10 handlade om slutleverans. Fokus låg inte på nya features, utan på att stänga risker som kunde stoppa demonstrationen: deployed compile, gammal browser-state, dokumentation och release-metadata.

Viktigast: compile fungerar nu i deployed miljö. Tidigare kunde scenvideor laddas upp och godkännas, men compile gav status 500 på Cumulus. Felet isolerades och löstes genom att compile-servern läser egna uppladdade filer från upload-volymen.

## Fokus

- Lösa deployed compile på Cumulus.
- Rensa gammal sessionbunden media från editorn.
- Uppdatera README, `AI_PROJECT_GUIDE.md` och `ai-context`.
- Förbereda slutrapport, testrapport och wiki.
- Samla kvarstående risker för fortsatt arbete.

## Genomfört arbete

| Område | Issues | Testfall | Resultat |
|--------|--------|----------|----------|
| Compile i deployed miljö | #167 | TC-CF1 till TC-CF3 (#168-171) | Status 500 vid compile löstes. Uppladdade scenvideor används nu direkt från serverns upload-volym. |
| Stale media i editor | #169 | TC-SR1 till TC-SR4 (#161-164) | Gamla sessionbundna mediareferenser återställs så att editorn inte visar otillgängliga scenvideor som godkända. |
| Uppdatering kontextfiler för AI samt README | #172 | Inte tillämpligt | README, `AI_PROJECT_GUIDE.md`, `ai-context`, version och privat licensmetadata uppdaterades. |
| Slutdokumentation | Wiki | Inte tillämpligt | Testrapport 6, denna iterationsrapport och slutrapport togs fram som avslutande dokumentation. |

## Testning

Se **Testrapport 6** för detaljer.

Kort resultat:

- `npm run verify` passerade för app och compile-server.
- GitLab CI kör lint, typecheck och test separat.
- Cumulus-test bekräftade FFmpeg-rendering i deployed miljö.
- Production-lik `/api/assets/videos/...` URL fungerade.
- Gamla sessionbundna mediareferenser rensas så att editorn inte visar otillgängliga scenvideor som godkända.
- Slutlig och omfattande E2E systemtestning i Cumulus godkändes.

Lärdom: gröna pipelines räcker inte. Manuell systemtestning i deployed miljö behövs för att hitta runtime-fel.

## Tidsuppföljning

Nedan sammanfattas veckans genomförda arbete per kategori, med tillhörande tidsestimat och faktiskt nedlagd tid:

| Område | Estimate | Spend | Kommentar |
|--------|----------|-------|-----------|
| Cumulus/compile-fix #167 | 2h | 1h 45min | Felsökningen krävde isolerat Docker-test på Cumulus. |
| Stale media-fix #169 | 2h 30min | 1h 5min | Lösningen blev mindre än väntat när orsaken hittades. |
| Docs/licens #172 | 1h | 3h 10min | Korrekturläsning och referensuppdatering tog längre tid. |
| Dokumentation och slutkontroll | 20h | 16h 45min | Slutrapport, testrapport och Wiki-kontroll behövde samordnas. |
| Planering och individuell presentaiton | 3h | 4h 55min | Genomförande av presentation, samt slutplanering, omstrukturering av dokumentation och rensning av att-göra-listan inför kursens sista vecka. |
| **Totalt** | **28h 30min** | **27h 40min** | Kort vecka, men flera avslutande moment. |

## Versionhantering

Den deployade bugfixen motsvarar patch-version `1.0.1`, eftersom den löste ett fel utan att ändra publik funktionalitet. Projektet är markerat som privat/proprietary. Taggen blev `v1.0.1`.

## Koppling till kursmaterial

Vecka 10 knyter ihop flera kursmål:

* **Versionshantering:** arbete sker via branch, MR och tagg.
* **CI/CD:** verifiering, build och deployment till Cumulus.
* **Testning:** kombination av automatiska tester, manuella testfall och E2E systemtest i deployed miljö.
* **Kravspårbarhet:** issues stängs via MR och testfall kopplas till varje fix.
* **Dokumentation:** Wiki, README och ai-context hålls uppdaterade.
* **Etik och ansvar:** fel i deployed miljö dokumenteras och åtgärdas i stället för att döljas.

## Uppdaterad risklista efter kursen

| Risk | Konsekvens | Nästa åtgärd |
|------|------------|--------------|
| Compile-servern är byggd snabbt för MVP-demo | Backend kan bli svår att vidareutveckla | Byt till tydligare render-service och mogen FFmpeg-lösning, troligen Python-baserad. |
| Preview och renderad video skiljer sig | Användaren kan få annat resultat än väntat | Dokumentera skillnader och förbättra render-kontraktet iterativt. |
| Web och mobil beter sig olika vid media/export | Mobilrelease kan kräva extra arbete | Testa Expo-app på fysisk mobil efter kursen. |
| Storage är lokal/containerbaserad | Filer kan sakna långsiktig persistens | Inför Supabase/GCS eller motsvarande lagring när MVP:n växer. |
| Editorverktygen kräver fortfarande skroll | Svårare att se ändringar live | Fortsätt komprimera paneler och återanvänd UI-komponenter. |
| Testpyramiden är ännu inte balanserad | För få automatiserade systemtester | Lägg till automatiska E2E-tester för kritiska flöden efter kursslut |
| Code coverage mäts inte | Svårt att kvantifiera testernas omfång | Inför coverage i Jest/Vitest senare, men inte som kurskrav här. |

## Slutsats

MVP:n är demonstrerbar och har ett komplett flöde. Det går från Template-JSON till scenvideor, compile-server, FFmpeg-rendering och export. Kvarstående arbete hör främst till produktionsmognad, automatisk E2E-testning och fortsatt refaktorering.

För mer diskussion om kvarstående buggar, koppling tilll vision och fortsatt utveckling, se **Slutrapport**.