# Yttrande

Dnr: TM 2026/1212-7
Datum: 2026-12-16
Ärendemening: Uppdrag att publicera nyhet om myndighetens förstärkning med tretton befattningshavare
Avser: Tjänsteskrivelse, version 1 (TM 2026/1212-3)

Förslaget har prövats mot WCAG 2.1 AA och mot webbplatsens lägen Lättläst, Lyssna och Teckenspråk, enligt Myndighetens skrivregler punkterna 17 och 18. Prövningen omfattar posten i NEWS i den lydelse som framgår av tjänsteskrivelsen avsnitt 3, med de ändringar som föreslås av juristen, språkgranskaren och webbredaktören (TM 2026/1212-4, TM 2026/1212-5 och TM 2026/1212-6).

Lägenas funktion har kontrollerats i `assets/site.js` (funktionerna `renderNewsArticles`, `renderNews`, `sign`, `toSigns`, `morseText` och `morseTones` samt morsetabellen), `assets/style.css`, `tools/teckensprak.mjs` och `assets/teckensprak-data.js`. Texten har ännu inte förts in på webbplatsen, och `node tools/teckensprak.mjs` har inte körts inom ramen för prövningen. Ordlistans täckning har bedömts mot den nuvarande `assets/teckensprak-data.js`, som inte har ändrats.

## Iakttagelser

### Lägenas funktion

1. **Lättläst.** Läget ändrar endast typsnitt och textstorlek (`body.lattlast`, förstoring 2, vid smal skärm 1,4). Punktlistan, fetstilen och fotnotsstycket förstoras i samma förhållande som övrig text. Fotnotsstycket i `<small>` återges i omkring 14 bildpunkter i vanligt läge och i dubbel storlek i läget Lättläst, i textfärgen för brödtext. Förslaget hänvisar inte till typografi eller utskriftsformat, och några textdelar med `lattlast-only` eller `not-lattlast` behövs inte. Någon ändring behövs inte.

2. **Teckenspråk.** Läget byter ut varje ord i textnoderna mot dess transkription och bokstaverar ord som saknas i ordlistan. Siffror, fotnotsmarkeringar, parenteser och tankstreck lämnas oförändrade. Punktlistan och fotnotsstycket behåller därmed sin uppställning, och fetstilen i förteckningen behålls. Länktexter omvandlas på samma sätt som övrig text, varvid länkarna fungerar. Någon ändring behövs inte.

3. **Lyssna.** Läget spelar upp textinnehållet i `main` i morsekod, sedan elementen har tagits bort. Tecken som saknas i morsetabellen utelämnas utan att ersättas. I förslagets text är tankstrecket (–) det enda tecken som saknas i tabellen. Följande uppgifter påverkas:

   a) Tankstrecket som inleder citatet återges inte. Citatet inleds därmed utan markering. Förhållandet gäller samtliga pressmeddelanden med citat och föranleder ingen ändring.

   b) Handläggningstiden "14–22 månader" i fotnoten återges som ett sammanhängande tal ("1422"). Uppställningen är densamma som för samtliga handläggningstider på webbplatsen och föranleder ingen ändring i detta ärende (jfr TM 2026/1210-8, iakttagelse 3 c).

   Parenteser, kolon, punkt, komma och bindestreck finns i tabellen och återges. Uppläsningen av nyheten i lydelsen enligt tjänsteskrivelsen omfattar omkring 490 ord och tar med webbplatsens hastighet omkring 35 minuter i anspråk. Uppläsningen av sidan Nyheter förlängs i motsvarande mån. Startsidan återger endast nyhetens rubrik. Någon ändring behövs inte.

4. **Fotnotsmarkering.** Tjänsteskrivelsen markerar fotnoterna med siffra i `<sup>`. Läget Lyssna sammanfogar textnoderna med mellanslag, varför siffran återges som ett eget ord efter föregående skiljetecken. Skärmläsare läser siffran som en vanlig siffra. Språkgranskarens samlade lydelse (TM 2026/1212-5, iakttagelse 13) återger markeringen med de upphöjda tecknen ¹ och ². Dessa tecken saknas i morsetabellen och återges inte i läget Lyssna (jfr TM 2026/1210-8, iakttagelse 10). Markeringen ska därför i koden skrivas som siffran i `<sup>`, både i texten och i fotnotsstycket, och inte med de upphöjda tecknen.

5. **Fotnoternas läsordning.** Fotnotsstycket står sist i nyheten, efter det stycke som innehåller den sista markeringen. Läsordningen är meningsfull (WCAG 1.3.2), och sambandet mellan markering och fotnot framgår av numreringen och av att båda står inom samma nyhet (WCAG 1.3.1). Att markeringen länkas till fotnoten krävs inte. Radbrytningen (`<br>`) mellan fotnoterna överensstämmer med noterna till tabell 4.2b på sidan Om myndigheten och kan behållas. Fotnoten om handläggningstid följer i språkgranskarens lydelse efter hänvisningen "(blankett TMV 101)." Siffran 1 skiljs från blankettnumret genom parentes och punkt, och någon sammanblandning uppstår därför inte i läget Lyssna eller för skärmläsare.

### Rubriker och listor

6. **Rubrikordning.** Nyhetens rubrik återges av befintlig kod som rubrik på nivå 2 under sidans rubrik Nyheter på nivå 1. Nyheten innehåller inga underrubriker. Befattningarna i förteckningen anges i `strong` och inte som rubriker, vilket är riktigt, då de inleder punkter i en lista (WCAG 1.3.1 och 2.4.6). Någon ändring behövs inte.

7. **Punktlistan.** Förteckningen uppmärks som punktlista (`ul`) med tretton punkter. Skärmläsare anger att en lista med tretton punkter följer, och listan föregås av en inledande mening. Varje punkt inleds med befattningen, avslutad med punkt, och ansvarsområdet följer som egen mening. Punkterna läses därmed begripligt i samtliga lägen. Stryks efternamnen enligt språkgranskarens iakttagelse 3 bokstaveras de inte i läget Teckenspråk. Någon ändring behövs inte.

### Länktexter

8. **Blankett TMV 101.** Länktexten "blankett TMV 101" uppfyller kravet i WCAG 2.4.4, eftersom länkens syfte framgår av den omgivande meningen. Länktexten bör dock omfatta såväl blankettnummer som benämning, så att länkens syfte framgår även när länkar läses upp utan sammanhang, i överensstämmelse med TM 2026/1210-8, iakttagelse 11: `<a href="tjanst.html?id=101">blankett TMV 101 Ansök om inbrottstillstånd</a>`. Språkgranskaren bör pröva om meningen med anledning härav behöver justeras, då ansökan om inbrottstillstånd redan omnämns i meningen.

9. **Övriga länkar.** Länken från startsidan har nyhetens rubrik som länktext och är beskrivande. Den länk till `om-myndigheten.html#jobb` som webbredaktören föreslår (TM 2026/1212-6, iakttagelse 12) har länktexten "rekrytering av handläggare till Inbrottskön", som är beskrivande. Detsamma gäller en eventuell länk från "TJUVFS 2026:404" till `myndighetsinstruktion.html`.

### Teckenspråksordlistan

10. **Körning av verktyget.** Verktyget `tools/teckensprak.mjs` hämtar ord från webbplatsens HTML-filer och från skripten i `assets/`, med undantag för `assets/teckensprak-data.js`, sedan elementen har tagits bort. Nyhetens text omfattas därmed när posten har förts in i NEWS i `assets/site.js`. Verktyget ska köras efter att posten har förts in i ärendets gren och på nytt efter varje senare textändring, bland annat sedan efternamnen har strukits och sedan grenen har uppdaterats mot huvudgrenen enligt webbredaktörens iakttagelse 16 (skrivreglerna punkt 18). Den genererade filen `assets/teckensprak-data.js` ska föras in i ärendets gren tillsammans med textändringen.

11. **Täckning.** Nyhetens text i lydelsen enligt tjänsteskrivelsen innehåller omkring 250 olika ord, varav omkring 120 saknar transkription i den nuvarande ordlistan. Bland dessa finns ord som inte tidigare förekommer på webbplatsen, bland annat befattningshavare, omvärldsbevakare, tillgänglighetssamordnare, kvalitetssamordnare, nyhetsrapporteringen och statistikproduktion, samt ord som redan förekommer men bokstaveras. En del av de nya orden kan efter körningen få transkription genom verktygets regler för böjningar och sammansatta ord. Övriga bokstaveras. Utan körning bokstaveras samtliga nya ord. Bokstavering är förenlig med de uppgifter om läget som myndigheten har offentliggjort (nyheten den 22 oktober 2026). Täckningen kontrolleras på nytt sedan verktyget har körts.

### Övrigt

12. **Typ och datum.** Typ och datum återges av befintlig kod i formen "Pressmeddelande | 21 december 2026". Lodstrecket läses av vissa skärmläsare upp och saknas i morsetabellen. Förhållandet gäller samtliga poster i NEWS och föranleder ingen ändring i detta ärende.

13. **Kontrast och tangentbordsnavigering.** Förslaget innehåller inga nya färger, bilder eller interaktiva element utöver länkar. Alternativtexter behövs inte. Kraven i WCAG 1.4.3, 1.1.1 och 2.1.1 påverkas inte.

## Ställningstagande

Tillgänglighetssamordnaren tillstyrker förslaget med ändringar.

Nyheten fungerar i lägena Lättläst, Lyssna och Teckenspråk utan kodändring. Fotnotsmarkeringen ska skrivas som siffra i `<sup>` och inte med upphöjda tecken (iakttagelse 4), och länktexten till blankett TMV 101 bör omfatta blankettens benämning (iakttagelse 8). Efter att ändringarna har lagts in på webbplatsen i ärendets gren ska `node tools/teckensprak.mjs` köras och `assets/teckensprak-data.js` föras in i grenen, varefter tillgänglighetssamordnaren kontrollerar ändringarna på nytt (arbetsordningen 4 § 9).

Sjöberg
Tillgänglighetssamordnare
