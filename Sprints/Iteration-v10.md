---
title: Iterationsrapport – vecka 10
---
## Reflektion

Vecka 10 blev kort eftersom kursen går mot slutleverans. Fokus låg därför inte på nya features, utan på att stänga de sista riskerna som kunde stoppa demonstrationen: deployed compile, gammal browser-state, dokumentation och release-metadata.

Det viktigaste resultatet är att compile-flödet nu fungerar i deployed miljö. Tidigare kunde scenvideor laddas upp och godkännas, men compile misslyckades med status 500 på Cumulus. Felet isolerades, testades och löstes genom att compile-servern läser egna uppladdade filer från upload-volymen i stället för att vara beroende av att hämta samma filer via publik URL.

## Fokus under iterationen

* Få deployed app och compile-server att fungera tillsammans.
* Felsöka status 500 i Cumulus utan att göra större ändringar än nödvändigt.
* Säkerställa att gamla scenvideoreferenser inte lever kvar mellan sessioner.
* Uppdatera README, `AI_PROJECT_GUIDE.md`, `ai-context` och metadata.
* Förbereda dokumentation inför kursavslut.
* Dokumentera kvarstående risker för fortsatt utveckling efter kursen.

## Genomfört arbete

| Område | Issues | Testfall | Resultat |
|--------|--------|----------|----------|
| Compile i deployed miljö | #167 | TC-CF1 till TC-CF3 (#168-171)  | Status 500 vid compile löstes. Uppladdade scenvideor används nu direkt från serverns upload-volym. |
| Stale media i editor | #169 | TC-SR1 till TC-SR4 (#161-164) | Gamla sessionbundna mediareferenser återställs så att editorn inte visar otillgängliga scenvideor som godkända. |
| Uppdatering kontextfiler för AI samt README | #172 | Inte tillämpligt | README, `AI_PROJECT_GUIDE.md`, `ai-context`, version och privat licensmetadata uppdaterades. |
| Slutdokumentation | Wiki | Inte tillämpligt | Testrapport 6, denna iterationsrapport och slutrapport togs fram som avslutande dokumentation. |

## Testning

Detaljerad testning finns i **Testrapport 6**. Kort resultat:

* `npm run verify` passerade lokalt för både app och compile-server.
* GitLab-verifieringen är uppdelad i separata jobb för lint, typecheck och test.
* Cumulus-testet visade att compile-servern kan rendera med FFmpeg i deployed miljö.
* Test med production-lik URL till `/api/assets/videos/...` passerade.
* Stale session-state testades genom att gamla mediareferenser inte längre lever kvar som giltiga scenkällor.

Den viktigaste lärdomen är att gröna pipelines inte räcker ensamma; manuell systemtestning i deployed miljö behövdes för att upptäcka och verifiera runtime-felet.

## Tidsuppföljning

Nedan sammanfattas veckans genomförda arbete per kategori, med tillhörande tidsestimat och faktiskt nedlagd tid:

| Område | Estimate | Spend | Kommentar |
|--------|----------|-------|-----------|
| Cumulus/compile-fix #167 | 2h | 1h 45min | Felsökningen krävde isolerat Docker-test på Cumulus. |
| Stale media-fix #169 | 2h 30min | 1h 5min | Lösningen blev mindre än väntat när orsaken hittades. |
| Docs/licens #172 | 1h | 3h 10min | Korrekturläsning och referensuppdatering tog längre tid. |
| Dokumentation och slutkontroll | 20h | 10h 30min | Slutrapport, testrapport och Wiki-kontroll behövde samordnas.  |
| Planering och individuell presentaiton | 3h | 4h 55min | Genomförande av presentation, samt slutplanering, omstrukturering av dokumentation och rensning av att-göra-listan inför kursens sista vecka. |
| **Totalt** | **28h 30min** | **21h 25min** | Kort vecka, men flera avslutande moment. |

## Versionhantering

Under iterationen provades på release-metadata som övning. Den senaste deployade bugfixen motsvarar patch-version `1.0.1`, eftersom den löste ett produktionsnära fel utan att ändra publik funktionalitet.

Projektet markerades också privat/proprietary eftersom koden inte är tänkt som open source. Taggen för release är `v1.0.1`.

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

Iteration 10 handlade om att göra MVP:n demonstrerbar och stabil i rätt miljö. Det viktigaste problemet, deployed compile, är löst. Projektet har nu ett komplett flöde från Template-JSON till uppladdade scenvideor, compile-server, FFmpeg-rendering och nedladdningsbar output.

Mer detaljer om testningen finns i **Testrapport 6**. För mer diskussion om kvarstående buggar, vision, risker och fortsatt utveckling, se **Slutrapport**.