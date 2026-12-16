# Yttrande

Dnr TM 2026/1210-8
Datum: 2026-12-16
Avser: Tjänsteskrivelse, version 1 (TM 2026/1210-2)
Ärendemening: Myndighetens miljöarbete och uppdrag att främja stöld av fossilfria färdmedel

## Prövningens omfattning

Förslaget har prövats mot WCAG 2.1 AA och mot webbplatsens lägen Lättläst, Lyssna och Teckenspråk, enligt Myndighetens skrivregler punkterna 17 och 18. Prövningen omfattar den nya rubriken Miljöarbete på sidan Om myndigheten, pressmeddelandet och blankett TMV 304. Hänsyn har tagits till den tillförordnade generaltjuvdirektörens synpunkter (TM 2026/1210-3) och till yttrandena från statistikern (TM 2026/1210-4) och juristen (TM 2026/1210-5). Yttrandena från språkgranskaren och webbredaktören har inte förelegat vid prövningen.

Lägenas funktion har kontrollerats i `assets/site.js`, `assets/style.css`, `tools/teckensprak.mjs` och `assets/teckensprak-data.js`, samt mot befintliga tabeller och rubriker på `om-myndigheten.html`. Texten har ännu inte förts in på webbplatsen. Ordlistans täckning har därför bedömts genom att verktygets regler för ordval, böjningar och sammansatta ord har tillämpats på förslagets text, utan att `assets/teckensprak-data.js` har ändrats.

## Iakttagelser

### Lägenas funktion

1. **Lättläst.** Läget ändrar endast typsnitt och textstorlek (`body.lattlast`, förstoring 2, vid smal skärm 1,4). Någon särskild lättläst text skrivs inte (skrivreglerna punkt 17). Förslagets text hänvisar inte till typografi eller utskriftsformat, och några textdelar med `lattlast-only` eller `not-lattlast` behövs inte. Miljömålstabellen placeras i `div.table-wrap`, som vid förstoring medger vågrät rullning, på samma sätt som befintliga tabeller på sidan. Datatabeller omfattas av undantaget i WCAG 1.4.10. Någon ändring behövs inte.

2. **Teckenspråk.** Läget byter ut varje ord i textnoderna mot dess transkription och bokstaverar ord som saknas i ordlistan. Siffror, procenttecken, minustecken och fotnotsmarkeringar lämnas oförändrade. Tabeller, listor och fotnoter behåller därmed sin uppställning. Någon ändring behövs inte.

3. **Lyssna.** Läget spelar upp textinnehållet i `main` i morsekod. Tecken som saknas i morsetabellen i `assets/site.js` utelämnas utan att ersättas. Det gäller bland annat procenttecknet, minustecknet (−), tankstrecket (–), paragraftecknet samt de upphöjda tecknen ¹ och ². Följande uppgifter i förslaget påverkas:

   a) I miljömålstabellen återges "100 %" som "100", och "−25 %" som "25". Minustecknet bär i den sistnämnda raden uppgiftens innebörd.

   b) I fältet "Tätad yta, m²" återges enheten som "m".

   c) Handläggningstiden "7–9 månader" och perioden "september–april" återges som ett sammanhängande ord ("79", "septemberapril").

   d) Fotnotsmarkeringen ¹ återges inte, varken i punktlistan eller i fotnoten.

   Uppgifterna under a och b bör skrivas ut i ord, i enlighet med handlingsplanen för jämställdhetsintegrering på samma sida, där andelar anges med ordet "procent". Statistikerns förslag till lydelse "Minskad onödig nyproduktion till följd av stölder | 25 %" undanröjer minustecknet och tillstyrks. Uppgiften under c följer den uppställning som används för samtliga handläggningstider på webbplatsen och föranleder ingen ändring i detta ärende.

4. **Kodändring.** Inget av lägena behöver ändras för att förslaget ska kunna genomföras. Blankett TMV 304 förs in i `SERVICES` och dess särskilda uppgifter i `BLANKETT_RUTOR` i `assets/site.js`, där typerna kryssrutor (`check`), textruta (`text`) och kort fält (`short`) redan stöds. Del J (myndighetsläsbart format) med tillhörande textdelar för `not-lattlast`, `lattlast-only` och `morse-only` skapas av befintlig kod för varje blankett. Frågan om tecken som inte återges i läget Lyssna berör hela webbplatsen, bland annat tabellen Tillgreppsstatistik och diagram 4.2b, och bör, om den ska åtgärdas genom kodändring, beredas som ett eget ärende.

### Rubriknivåer

5. **Rubrikordning.** Miljöarbete föreslås som rubrik på nivå 2 med Miljömål, Prioriterade områden och Energieffektiv tillgreppsverksamhet på nivå 3. Ordningen överensstämmer med rubriken Jämställdhet och jämlikhet och hoppar inte över någon nivå (WCAG 1.3.1 och 2.4.6). Rubriken över råden är utformad som substantiv (skrivreglerna punkt 12). Rubriken på nivå 2 bör förses med id-attributet `miljoarbete`, i överensstämmelse med `jamstalldhet`, så att pressmeddelandets länk kan leda direkt till avsnittet.

6. **Löptext och citat.** Citattecknen i tjänsteskrivelsen anger den text som ska publiceras. Styckena bör föras in som vanliga stycken och inte som `blockquote`, som av skärmläsare presenteras som citat.

### Miljömålstabellen

7. **Uppmärkning.** Tabellen bör uppmärkas som befintliga tabeller på sidan, med kolumnrubriker i `thead` (`th`) och tabelltexten som `caption`. Tabellen har en rubrikrad och inga sammanslagna celler, varför kolumnrubrikerna kan kopplas till cellerna utan särskilda attribut. Kolumnen Målsättning bör ges klassen `num`. Klassen `catalogue` får inte användas, då den döljer tabellens tredje kolumn, i detta fall Status, vid smal skärm. Tabelltexten har inte godkänts (TM 2026/1210-3, Ej godkänt punkt 3). Den lydelse som slutligen godkänns förs in som `caption`.

8. **Läsordning.** Statuscellerna innehåller flera meningar. Cellerna läses i följd per rad i samtliga lägen och för skärmläsare. Någon ändring behövs inte.

### Punktlistor och fotnot

9. **Punktlistor.** De prioriterade områdena och råden bör uppmärkas som punktlista (`ul`), med inledande fetstil i `strong`, i överensstämmelse med befintlig uppställning på sidan. Inledningsorden återges som egna ord i samtliga lägen.

10. **Fotnotsmarkering.** Tecknet ¹ återges inte i läget Lyssna (iakttagelse 3 d). Markeringen bör skrivas som siffran 1 i `sup`, i punktlistan och i fotnoten. Siffran återges då som ett eget ord i läget Lyssna och läses av skärmläsare. Fotnoten bör utgöra ett eget stycke sist i avsnittet Prioriterade områden och inte föras samman med stycket om åtgärder som inte omfattas av arbetet, så att läsordningen blir meningsfull (WCAG 1.3.2). Lydelsen av fotnot 1 är föremål för statistikerns och juristens yttranden och prövas inte här.

### Länktexter

11. **Hänvisning till blankett TMV 304.** Hänvisningen "blankett Begär avdrag för tätningsmaterial (TMV 304)" saknar länk. Enligt skrivreglerna punkt 14 ska hänvisning ske i formen "blankett TMV 304" med länk till `tjanst.html?id=304`. Länktexten bör omfatta såväl blankettnummer som benämning, så att länkens syfte framgår även när länkar läses upp utan sammanhang (WCAG 2.4.4).

    Föreslagen lydelse: "Avdrag för egenanskaffat tätningsmaterial kan begäras på `<a href="tjanst.html?id=304">blankett TMV 304 Begär avdrag för tätningsmaterial</a>`."

    Detsamma gäller hänvisningen till TMV 301 i blankettens löptext och de hänvisningar till TMV 106 och TMV 803 som juristen har tillstyrkt (ändringsförslagen 4.4 och 4.8).

12. **Pressmeddelandet.** Avslutningen "Läs mer om myndighetens miljöarbete." bör utgöra länk till `om-myndigheten.html#miljoarbete`, i överensstämmelse med nyheten om handlingsplanen för jämställdhetsintegrering. Länktexten är beskrivande. Rubriken återges av befintlig kod som rubrik på nivå 2 under sidans rubrik Nyheter. Pressmeddelandets id och länken från startsidan bildas av publiceringsdatumet, varför pressmeddelandet inte kan publiceras utan datum. Datumet har inte godkänts (TM 2026/1210-3, Ej godkänt punkt 4).

### Blankett TMV 304

13. **Fält i del G.** Fälten kan föras in med befintliga typer: Materialslag och Fastighetsägaren har underrättats som `check`, Adress där materialet monterades som `text` och övriga som `short`. Varje fritextfält får av befintlig kod bilagor i handskrivet och maskinläsbart format samt en kopia i del J. Hjälptext kan inte anges för fält av typen `check`, vilket inte behövs för de två aktuella fälten.

14. **Enhet i fältet Tätad yta.** Benämningen "Tätad yta, m²" bör ändras till "Tätad yta, kvadratmeter", så att enheten återges i läget Lyssna och i blankettens utskrift i morsekod (iakttagelse 3 b). Enheten kWh i fältet Förhindrad värmeförlust återges och överensstämmer med blankett TMV 301.

15. **Fältet Fastighetsägaren har underrättats.** Fältet har endast svarsalternativet "Nej". För läsare som använder skärmläsare eller läget Lyssna framgår inte att något annat svarsalternativ saknas. Juristens förslag att fältet stryks eller kompletteras med "Ja" (TM 2026/1210-5, iakttagelse 25) tillstyrks även av detta skäl.

16. **Blankettens sida.** Blankettens sida får rubrik på nivå 1, och blanketten för utskrift ligger i ett avsnitt som döljs på skärm. Läget Lyssna spelar upp även det dolda avsnittet, i likhet med övriga blanketter. Någon ändring behövs inte.

### Teckenspråksordlistan

17. **Körning av verktyget.** Verktyget `tools/teckensprak.mjs` hämtar ord från webbplatsens HTML-filer och från skripten i `assets/`. Förslagets text omfattas därmed när den har förts in i `om-myndigheten.html` och `assets/site.js`. Verktyget ska köras efter att texten har förts in och på nytt efter varje senare textändring (skrivreglerna punkt 18). Den genererade filen `assets/teckensprak-data.js` ska föras in i ärendets gren tillsammans med textändringen.

18. **Täckning.** Förslaget innehåller omkring 140 ord som inte förekommer på webbplatsen. Av dessa får omkring 100 tecken efter körning, bland annat kartong, tejp, kvadratmeter, miljöarbete, klimatpåverkan och tomgångskörning. Övriga bokstaveras, bland annat bör, elcyklar, fossilfria, förnybar, ruttplanering, tätningsmaterial och regleringsbrevet. Ordlistan bygger på en kopia av Svenskt teckenspråkslexikon och kan inte kompletteras inom ramen för ärendet. Bokstavering är förenlig med de uppgifter om läget som myndigheten har offentliggjort. Någon ändring behövs inte.

### Övrigt

19. **Kontrast och tangentbordsnavigering.** Förslaget innehåller inga nya färger, bilder eller interaktiva element utöver länkar. Alternativtexter behövs inte. Kraven i WCAG 1.4.3, 1.1.1 och 2.1.1 påverkas inte.

## Ställningstagande

Tillgänglighetssamordnaren tillstyrker förslaget med ändringar.

Förslaget fungerar i lägena Lättläst, Lyssna och Teckenspråk utan kodändring. Före beslut bör ändringarna enligt iakttagelserna 3 a, 5, 7, 10, 11, 12 och 14 göras. Ändringen av fältbenämningen i TMV 304 (iakttagelse 14) avser ett fält som har godkänts av den tillförordnade generaltjuvdirektören (TM 2026/1210-3, Godkänt punkt 8) och bör redovisas i föredragningspromemorian som en uppgift som ännu inte har godkänts.

Ärendet har återremitterats genom statistikerns yttrande. Tillgänglighetssamordnaren återremitterar inte särskilt. Efter att ändringarna har lagts in på webbplatsen i ärendets gren ska `node tools/teckensprak.mjs` köras, varefter tillgänglighetssamordnaren kontrollerar ändringarna på nytt (arbetsordningen 4 § 9).

Sjöberg
Tillgänglighetssamordnare
