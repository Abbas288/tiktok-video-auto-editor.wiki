---
title: Studenttest och feedback från kurskamrat
---
## Syfte

Den här sidan dokumenterar extern testning av appen inom kursgruppen. Fokus ligger på feedback från Wasim och hur den förbättrade appens felhantering.

## Testare

Wasim Almuhtadi testade projektet som kurskamrat och bidrog med issue och MR.

## Huvudfeedback

Wasim identifierade att startsidan inte gav användaren tydlig feedback när templates inte kunde laddas. Felet loggades i console, men UI visade inte problemet.

## Bidrag

**Issue:** Fix: Show error message when templates fail to load  
**MR:** !2  
**Estimate:** 1h  
**Spend:** 20m  
**Resultat:** Merged och closed.

## Effekt på appen

Ändringen förbättrade robusthet och användarupplevelse:

- användaren får synligt felmeddelande
- loading-spinnern stannar vid fel
- felet blir begripligt utan devtools
- appen hanterar template-fel mer professionellt

## Egen analys

Den här feedbacken var värdefull eftersom den pekade på ett vanligt AI-/MVP-problem: appen kan tekniskt hantera ett fel men ändå misslyckas UX-mässigt om användaren inte förstår vad som hände.

Enkla förbättringar som bör prioriteras senare:

| Område | Förbättring |
|--------|-------------|
| Template-laddning | Lägg till retry eller tydligare “try again”. |
| Felmeddelanden | Samla återkommande felkomponenter. |
| Testning | Lägg till fler defect tests för trasig data. |
| Integrationstest | Testa fler flöden mellan repository, state och UI. |
| E2E | Automatisera kritiska användarflöden med Playwright. |

## Koppling till QA

Testet visar att QA inte bara handlar om att funktioner fungerar i lyckade fall. Defect testing behövs för att kontrollera att appen också beter sig rimligt när något går fel.

## Slutsats

Wasims bidrag förbättrade appens felhantering och gjorde startsidan mer användbar. Det gav också en tydlig lärdom: användaren ska aldrig behöva öppna console för att förstå varför appen inte fungerar.
