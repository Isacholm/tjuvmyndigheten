# Yttrande

Dnr TM 2026/1211-7
Datum: 2026-12-16
Avser: Tjänsteskrivelse, version 1 (TM 2026/1211-2)
Ärendemening: Skälig anpassning av tillgrepp för verksamhetsutövare med funktionsvariation

## Prövningens omfattning

Förslaget har prövats mot WCAG 2.1 AA och mot webbplatsens lägen Lättläst, Lyssna och Teckenspråk, enligt Myndighetens skrivregler punkterna 17 och 18, samt mot skrivreglerna punkterna 10 och 16. Prövningen omfattar avsnittet Funktionsrätt i tillgreppsverksamheten på sidan Om myndigheten samt blanketterna TMV 110 och TMV 807. Hänsyn har tagits till den tillförordnade generaltjuvdirektörens synpunkter (TM 2026/1211-3) och till juristens yttrande (TM 2026/1211-4). Yttrandena från språkgranskaren och webbredaktören har inte förelegat vid prövningen.

Lägenas funktion har kontrollerats i `assets/site.js`, `assets/style.css`, `tools/teckensprak.mjs` och `assets/teckensprak-data.js`, samt mot befintliga rubriker på `om-myndigheten.html`. Texten har ännu inte förts in på webbplatsen. Ordlistans täckning har därför bedömts genom att verktygets regler för ordval, böjningar och sammansatta ord har tillämpats på förslagets text, utan att `assets/teckensprak-data.js` har ändrats.

## Iakttagelser

### Lägenas funktion

1. **Lättläst.** Läget ändrar endast typsnitt och textstorlek. Någon särskild lättläst text skrivs inte (skrivreglerna punkt 17). Förslagets text hänvisar inte till typografi eller utskriftsformat, och några textdelar med `lattlast-only` eller `not-lattlast` behövs inte. Någon ändring behövs inte.

2. **Teckenspråk.** Förslagets text innehåller inga tabeller eller fotnoter. Rubriker, stycken och kursiverade ord behåller sin uppställning när orden byts ut mot transkriptioner. Någon ändring behövs inte.

3. **Lyssna.** Samtliga tecken i förslagets text, utom asteriskerna för kursiv stil i tjänsteskrivelsen, finns i morsetabellen i `assets/site.js`. Kursiv stil uppmärks på webbplatsen med `em` och påverkar inte uppspelningen. Handläggningstiderna 22 och 16 månader anges utan tankstreck och återges oförändrade. Någon ändring behövs inte.

4. **Kodändring.** Inget av lägena behöver ändras för att förslaget ska kunna genomföras. Blanketterna TMV 110 och TMV 807 förs in i `SERVICES` i `assets/site.js`, i kategorierna `tillstand` respektive `ovrigt`. Förslaget innehåller inga särskilda uppgifter för del G, varför blanketterna inte förs in i `BLANKETT_RUTOR`. Befintlig kod anger då att del G inte ska fyllas i och skapar del J (myndighetsläsbart format) med tillhörande textdelar för `not-lattlast`, `lattlast-only` och `morse-only`.

### Rubriknivåer

5. **Rubrikordning.** Funktionsrätt i tillgreppsverksamheten föreslås som rubrik på nivå 2 med Skälig anpassning, Terminologi och Tillgängliga tillgreppsobjekt på nivå 3. Ordningen överensstämmer med rubriken Jämställdhet och jämlikhet och hoppar inte över någon nivå (WCAG 1.3.1 och 2.4.6). Rubriken på nivå 2 bör förses med id-attributet `funktionsratt`, i överensstämmelse med `jamstalldhet`. Placeringen direkt efter Jämställdhet och jämlikhet och före Tjuvombudsmannen, enligt juristens iakttagelse 18, påverkar inte rubrikordningen.

6. **Löptext och citat.** Citattecknen i tjänsteskrivelsen anger den text som ska publiceras. Styckena bör föras in som vanliga stycken och inte som `blockquote`, som av skärmläsare presenteras som citat.

### Länktexter

7. **Hänvisningar till blanketterna TMV 110 och TMV 807.** Hänvisningarna saknar länk och följer inte formen i skrivreglerna punkt 14. Länktexten bör omfatta såväl blankettnummer som benämning, så att länkens syfte framgår även när länkar läses upp utan sammanhang (WCAG 2.4.4).

   Föreslagen lydelse: "Ansökan görs på `<a href="tjanst.html?id=110">blankett TMV 110 Ansök om skälig anpassning av tillgrepp</a>`." respektive "Utdrag ur förteckningen kan begäras på `<a href="tjanst.html?id=807">blankett TMV 807 Begär utdrag ur förteckning över tillgängliga tillgreppsobjekt</a>`."

   Hänvisningen till TMV 110 i löptexten för TMV 807 bör på samma sätt förses med länk.

### Listor och blankettfält

8. **Listor.** Förslaget innehåller inga punktlistor. Om de två åtgärder som anpassningen avser, tidpunkt i tillgreppskalendern och val av tilldelat tillgreppsobjekt, ställs upp som lista bör den uppmärkas som punktlista (`ul`). Någon ändring behövs inte.

9. **Blankettfält.** Blanketterna saknar särskilda fält (iakttagelse 4). Blanketternas sidor får rubrik på nivå 1, och blanketterna för utskrift ligger i ett avsnitt som döljs på skärm och som spelas upp i läget Lyssna, i likhet med övriga blanketter. Någon ändring behövs inte.

### Ordet funktionsvariation

10. **Användning.** Ordet "funktionsvariation" används i inledningen, under Skälig anpassning och i den korta beskrivningen av TMV 110, i enlighet med skrivreglerna punkt 10 och den tillförordnade generaltjuvdirektörens allmänna synpunkt 1. Ordet "funktionsnedsättning" förekommer endast i konventionens officiella namn, som återges oförändrat. Benämningen "funktionsrätt" avser ett rättighetsområde och inte den enskilde, och är förenlig med punkt 10.

11. **Avsnittet Terminologi.** Avsnittet anger att ordet *funktionshinder* används där begränsningen utgörs av omgivningen, och att ordet därmed förekommer på samtliga blanketter. Användningen är oförenlig med skrivreglerna punkt 10. Uppgiften motsägs vidare av blankettförteckningen (TM 2026/1211-4, iakttagelse 10). Tillgänglighetssamordnaren instämmer i juristens bedömning att avsnittet bör utgå. Utgår avsnittet bortfaller även rubriken Terminologi, utan att rubrikordningen i övrigt påverkas.

### Framställningen av den enskilde

12. **Avsnittet i sin helhet.** Inledningen och avsnittet Skälig anpassning anger att anpassningen avser tidpunkt i tillgreppskalendern och val av tilldelat tillgreppsobjekt, det vill säga myndighetens tilldelning och schemaläggning. Texten anger inte att verksamhetsutövaren med funktionsvariation har sämre förmåga att bedriva verksamheten, och är i denna del förenlig med skrivreglerna punkt 16 och med den tillförordnade generaltjuvdirektörens synpunkt (TM 2026/1211-3, Godkänt punkt 1).

13. **Uppdelningen i avsnittet Terminologi.** Uppdelningen mellan begränsningar som "avser den enskilde" och begränsningar som utgörs av omgivningen förlägger en begränsning hos verksamhetsutövaren. Uppdelningen är oförenlig med skrivreglerna punkt 16. Frågan bortfaller om avsnittet utgår enligt iakttagelse 11.

14. **Meningen om handläggningstiden.** Meningen "Under handläggningstiden ska tillgreppet genomföras utan anpassning", som förekommer i avsnittet och i TMV 110, riktar en skyldighet mot den enskilde och inte mot myndighetens förvaltning. Den sökande hänvisas därigenom att under 22 månader bedriva verksamheten utan den anpassning som myndighetens tilldelning kan behöva. Meningen är oförenlig med skrivreglerna punkt 16. Tillgänglighetssamordnaren instämmer i juristens förslag att meningen utgår eller ersätts med en upplysning om att möjligheten till av- och ombokning enligt TMV 803 inte påverkas (TM 2026/1211-4, iakttagelse 7).

15. **Blankettens benämning.** Benämningen "Ansök om skälig anpassning av tillgrepp" anger att anpassningen avser tillgreppet och inte den sökande. Benämningen är förenlig med skrivreglerna punkt 16. Någon ändring behövs inte.

16. **Utdrag i myndighetsläsbart format.** Att utdrag ur förteckningen lämnas i myndighetsläsbart format har godkänts (TM 2026/1211-3, Godkänt punkt 3) och är förenligt med uppgifterna om blankett TMV 910. Tillgänglighetssamordnaren har ingen erinran.

### Teckenspråksordlistan

17. **Körning av verktyget.** Verktyget `tools/teckensprak.mjs` hämtar ord från webbplatsens HTML-filer och från skripten i `assets/`. Förslagets text omfattas därmed när den har förts in i `om-myndigheten.html` och `assets/site.js`. Verktyget ska köras efter att texten har förts in och på nytt efter varje senare textändring (skrivreglerna punkt 18). Den genererade filen `assets/teckensprak-data.js` ska föras in i ärendets gren tillsammans med textändringen.

18. **Täckning.** Förslaget innehåller omkring 30 ord som inte förekommer på webbplatsen. Av dessa får omkring 20 tecken efter körning, bland annat anpassning, tidpunkt, utdrag, tillgängliga och konvention. Ordet funktionsvariation återges som en sammansättning av två tecken. Övriga bokstaveras, bland annat skälig, uppfyller, Boverkets och byggregler. Ordlistan bygger på en kopia av Svenskt teckenspråkslexikon och kan inte kompletteras inom ramen för ärendet. Bokstavering är förenlig med de uppgifter om läget som myndigheten har offentliggjort. Någon ändring behövs inte.

### Övrigt

19. **Kontrast och tangentbordsnavigering.** Förslaget innehåller inga nya färger, bilder eller interaktiva element utöver länkar. Alternativtexter behövs inte. Kraven i WCAG 1.4.3, 1.1.1 och 2.1.1 påverkas inte.

## Ställningstagande

Tillgänglighetssamordnaren tillstyrker förslaget med ändringar.

Förslaget fungerar i lägena Lättläst, Lyssna och Teckenspråk utan kodändring, och ordet funktionsvariation används i enlighet med skrivreglerna punkt 10. Före beslut bör ändringarna enligt iakttagelserna 5, 7 och 14 göras och avsnittet Terminologi utgå (iakttagelserna 11 och 13). Ändringarna avser text som inte har godkänts av den tillförordnade generaltjuvdirektören (TM 2026/1211-3, Ej godkänt punkterna 1 och 3).

Tillgänglighetssamordnaren återremitterar inte särskilt, utan förutsätter att ändringarna beaktas i tjänsteskrivelsen i version 2. Efter att ändringarna har lagts in på webbplatsen i ärendets gren ska `node tools/teckensprak.mjs` köras, varefter tillgänglighetssamordnaren kontrollerar ändringarna på nytt (arbetsordningen 4 § 9).

Sjöberg
Tillgänglighetssamordnare
