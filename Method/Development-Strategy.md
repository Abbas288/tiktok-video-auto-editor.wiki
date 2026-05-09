# Development Strategy

## Min ursprungliga plan

När projektet började var min plan att ha kontroll över implementationen och vara helt involverad i det faktiska kodskrivandet. Detta arbetssätt byggde på ett antagande som visade sig vara felaktigt, nämligen att jag skulle ha tillräckligt med tid för ren implementation.

## Varför planen inte höll

I vecka 4 insåg jag att den ursprungliga strategin var ohållbar. Kursen kräver mycket tid till annat, till exempel teori, litteraturläsning, presentationer och dokumentation. Med den korta tid som fanns kvar för kodning, och i en tung stack (React Native, TypeScript, Expo och Zustand), hade manuellt arbete resulterat i en för enkel applikation. Strategin passade helt enkelt inte projektets verkliga tidsbegränsningar.

## Strategibytet

Företaget jag bygger appen för arbetar redan med Claude AI-agenter för att generera kod. Därför var det naturligt att ställa om. I vecka 4 (iteration 3) gjorde jag ett strategibyte och började se AI som en hävstång istället för fusk.

Idag är målet att arbeta utifrån en blandad strategi. Jag använder AI för hastighet, men förlitar mig på min egen kunskap för riktning, optimering och kvalitet. Detta är ingen genväg, utan ett modernt sätt att driva projektet.

**Hur jag fördelar arbetet:**

* **AI:ns roll:** Volym och hastighet. Framtagande av boilerplate, första utkast av logik och hantering av repetitivt kodskrivande.
* **Min roll:** Kvalitet och styrning. Utvärdering av arkitektur, omstrukturering av kodansvar, kodoptimering och manuell finjustering av affärslogiken.

## Min roll i projektet

Det viktigaste med strategibytet är hur min egen roll har skiftat. Jag ser mig inte längre i första hand som den som "knappar in kod". Istället tar jag an rollen som arkitekt och kvalitetssäkrare. Jag sätter ramarna, styr systemet och säkerställer att det som byggs faktiskt håller.

Jag lägger nu min huvudsakliga tid på:

* Kravspecifikation och arkitektur
* Testning och verifiering
* Dokumentation och prioritering

## Snabb kod = snabba buggar

Det jag måste ha i bakhuvudet är att snabb kodproduktion också innebär snabb buggproduktion. Det har blivit tydligt att mängden kod inte längre är flaskhalsen. Flaskhalsen är istället min förmåga att verifiera kvaliteten på koden som produceras. Detta kräver en helt ny nivå av disciplin i mitt dagliga arbete under sprinten för veckan.

**Detta innebär att jag måste:**

* Skriva tydliga krav innan jag genererar kod.
* Tänka på testbarhet när jag strukturerar moduler.
* Separera logik från presentation (UI) så att jag kan testa dem var för sig.
* Använda generativ AI för att accelerera utvecklingen, men inte lämna över det tekniska ansvaret.

## Versionshantering

För att hänga med utvecklingstakten och bibehålla systemets integritet tillämpar jag en feature-branching-strategi baserad på principerna för _Configuration Management_ (Sommerville, kap. 25).

Detta görs genom att:

* **Isolering:** Varje ny funktion utvecklas i en egen "Feature Branch" (t.ex. `issue-1-template-editorstate`). Detta förhindrar att ostabil kod korrumperar `main`-branchen (Software Evolution, kap. 9).
* **Spårbarhet:** Genom att använda _Conventional Commits_ och koppla varje branch till ett specifikt issue i GitLab skapas en tydlig historik.
* **Verifiering:** Innan en branch mergas tillbaka till `main` genomgår koden en självgranskning och manuell testning mot de uppsatta kraven. Detta fungerar som en kvalitetsgrind för den AI-genererade koden.

## Sammanfattning

Jag gick från att vilja koda det mesta själv till en strategi där generativ AI är motorn och jag är ratten. Det nya arbetssättet passar kursens tidsramar, speglar företagets förväntningar och förbereder mig för framtidens webbutveckling. Därför ser jag det som en passande väg framåt. Det viktigaste med detta skifte är att mitt mål har utvecklats: det handlar inte längre bara om att bygga snabbt, utan om att bygga snabbt utan att tappa kontrollen.