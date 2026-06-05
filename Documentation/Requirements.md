# Kravhantering

Denna sida ger en överblick över projektets Minimum Viable Product (MVP) och hur krav kategoriseras.

Detaljer kring specifik implementation, acceptanskriterier och verifiering hanteras i [GitLab Issues](https://gitlab.lnu.se/1dv613/student/af223qz/workspace/my-1dv613-project/-/issues) för att hålla wikin ren från duplicerad backlog. Alla formella krav spåras i [GitLab Requirements](https://gitlab.lnu.se/1dv613/student/af223qz/workspace/my-1dv613-project/-/requirements_management/requirements) med unika ID:n och länkas till testfall via aktuella main issues (såsom features, refactor eller fix).

## Kravmodell

Vi delar in projektets krav i fem övergripande kategorier:

* **Användarkrav:** Användarens mål och nytta på hög nivå i form av User Stories.
* **Systemkrav:** Vad systemet ska göra och dess tekniska begränsningar.
* **Funktionella krav:** Konkret funktionalitet och beteenden systemet måste ha.
* **Icke-funktionella krav:** Kvalitet, prestanda, säkerhet och användbarhet (ex. GDPR).
* **Organisationskrav:** Regler för utvecklingsprocess, verifiering och leverans.

## MVP-krav

Nedan följer en kondenserad sammanställning av kärnkraven för att systemet ska uppfylla MVP.

### 1. Användar- och funktionella krav

Systemets kärnfunktioner för användaren:

* **Projekthantering:** Importera en JSON-template, visa som projekt i översikten, öppna i editorn, döpa om och radera (med bekräftelse).
* **Förståelse:** Läsa template-guiden för att förstå innehållet och kunna kopiera AI-prompten från en code snippet-ruta.
* **Mediahantering:** Lägga till egna MP4-videor per scen. Systemet ska validera videolängd (neka för korta, kräva trimning för för långa) och tillåta byte/borttagning av klipp. Alla scener måste ha godkända källor innan preview/kompilering tillåts.
* **Redigering:** Justera centrala värden som textöverlägg, scene effects, övergångar och ljudvolym. Ändringar ska direkt påverka preview.
* **Export:** Starta kompilering via appen, visa status, samt öppna, spara (mobil) eller ladda ner (webb) den färdiga videon.

### 2. System- och icke-funktionella krav

Tekniska begränsningar och kvalitetsmål:

* **Robusthet & Felhantering:** Appen ska hantera ogiltig JSON, saknad/trasig media och kompileringsfel utan att krascha, och alltid ge användaren tydlig och begriplig feedback.
* **Datakontrakt:** Editor-state ska byggas från och uppdateras utan att förstöra JSON-template-kontraktet. Compile-payloads ska vara stabila.
* **Kompilering & Server:** Servern ska ha ett placeholder-läge och ett FFmpeg-läge (som renderar scener, text, effekter och ljud på MVP-nivå). Renderingsfel måste loggas tydligt för felsökning.
* **UX & Tillgänglighet:** Tydlig visuell feedback vid laddning/kompilering. Viktiga handlingar ska vara synliga utan onödig skrollning, ha god kontrast och vara lätta att interagera med på både mobil och webb. Destruktiva handlingar ska märkas ut tydligt.
* **Avgränsning:** Mobilappen analyserar/hämtar inte TikTok-videor själv. Preview i appen och slutgiltig server-renderad video behöver inte vara "pixel-perfect" identiska på MVP-nivå.

### 3. Organisationskrav och Process

Krav på hur arbetet bedrivs och kvalitetssäkras:

* **Spårbarhet:** Nya features, fixes och refaktoriseringar ska ha en issue med syfte, acceptanskriterier och kopplade testfall. (Dessa ska vara godkända innan en issue stängs). Fixes kräver ett reproducerbart problem.
* **Kodprocess:** Arbete sker i kortlivade brancher från `main`. Kodgranskning via Merge Requests. Relevant lokal- och CI/CD-verifiering ska passera före merge.
* **Kodkvalitet:** Följer projektets lagerarkitektur. Kritisk domän- och applikationslogik ska vara testbar. Refaktoriseringar får inte ändra användarbeteenden. För stora, svårlästa filer ska delas upp. _All AI-genererad kod ska granskas, förstås och testas innan den accepteras._
* **Leverans:** Produktion driftsätts via GitLab-jobbet `deploy_production`. Kursleveranser och releaser versionsmärks semantiskt. Dokumentation ska hållas uppdaterad och överlämningsbar (docs-issues får inte ändra kod).

## Utvecklingsstandarder

Dessa utgör teamets konventioner för arbetssätt och är inte systemkrav:

* **Kodstandard och förgreningsstrategi:** Se [Contributing](https://www.google.com/search?q=Contributing)
* **Språk/ramverk:** Se [Project Vision](https://www.google.com/search?q=Project-Vision)