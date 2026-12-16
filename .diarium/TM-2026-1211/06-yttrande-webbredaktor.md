# Yttrande

Dnr TM 2026/1211-6
Datum: 2026-12-16
Avser: Tjänsteskrivelse, version 1 (TM 2026/1211-2)
Ärendemening: Skälig anpassning av tillgrepp för verksamhetsutövare med funktionsvariation

## Prövningens omfattning

Förslaget har prövats mot webbplatsens uppbyggnad i dess nuvarande lydelse på huvudgrenen: sidan Om myndigheten (`om-myndigheten.html`), registren NAV, SERVICES, NEWS, GOOD_TO_KNOW och BLANKETT_RUTOR samt funktionerna för blankettsida, blankettförteckning, handläggningstider och bilageregister i `assets/site.js`, sidan Vanliga frågor och myndighetsinstruktionen (`myndighetsinstruktion.html`). Prövningen omfattar även förhållandet till det samtidigt beredda ärendet TM 2026/1210. Hänsyn har tagits till den tillförordnade generaltjuvdirektörens synpunkter (TM 2026/1211-3) och till juristens yttrande (TM 2026/1211-4). Innehållsliga frågor som har prövats av juristen prövas inte på nytt.

## Iakttagelser

### Placering på sidan Om myndigheten

1. **Sida, rubriknivå och ankare.** Avsnittet placeras på `om-myndigheten.html` som en rubrik på nivå 2, `<h2 id="funktionsratt">Funktionsrätt i tillgreppsverksamheten</h2>`. Ankaret följer sidans mönster, där rubriker på nivå 2 har ankare utan å, ä och ö (`jamstalldhet`, `tjuvombudsmannen`). Underrubrikerna Skälig anpassning och Tillgängliga tillgreppsobjekt anges på nivå 3 utan ankare, i överensstämmelse med underrubrikerna under Jämställdhet och jämlikhet.

2. **Plats på sidan.** Webbredaktören instämmer i juristens förslag (TM 2026/1211-4, iakttagelse 18). Avsnittet placeras omedelbart efter avsnittet Jämställdhet och jämlikhet, som avslutas med stycket "Arbetet följs upp av en arbetsgrupp ..." (rad 84), och före `<h2 id="tjuvombudsmannen">` (rad 86). Placeringen bör i tjänsteskrivelsen anges i förhållande till befintliga rubriker. Lydelsen "före Miljöarbete (TM 2026/1210)" hänvisar till en rubrik som inte finns på webbplatsen och bör utgå.

3. **Rubriknivå 2 i stället för underrubrik.** Avsnittet kan inte lämpligen föras in som underrubrik på nivå 3 under Jämställdhet och jämlikhet. Det avsnittet avslutas med handlingsplanen för jämställdhetsintegrering 2026–2028 och stycket om uppföljning, och en underrubrik efter dessa skulle kunna läsas som en del av handlingsplanen, som inte omfattar funktionsrätt.

4. **Metadata och delningsbild.** Sidans titel, beskrivning, `og:title`, `og:description` och `og:image` är fullständiga. Någon ändring behövs inte. Detsamma gäller `tjanst.html`, vars titel sätts av funktionen `renderService` utifrån blankettens titel.

### Förhållandet till TM 2026/1210

5. **Inbördes ordning.** TM 2026/1210 föreslår rubriken Miljöarbete på samma sida, omedelbart före Tjuvombudsmannen. Förslagen är förenliga. Om båda ärendena bifalls blir ordningen Jämställdhet och jämlikhet, Funktionsrätt i tillgreppsverksamheten, Miljöarbete, Tjuvombudsmannen. Funktionsrätten bör stå närmast Jämställdhet och jämlikhet, då båda avser likvärdiga villkor enligt 2 och 3 §§ TJUVFS 2026:404, medan miljöarbetet avser ett särskilt uppdrag. Bifalls endast ett av ärendena hamnar rubriken på samma plats, omedelbart efter Jämställdhet och jämlikhet. Placeringen har inte godkänts (TM 2026/1211-3, Ej godkänt punkt 2) och bör redovisas i föredragningspromemorian som en uppgift som ännu inte har godkänts.

6. **Samtidiga ändringar i samma filer.** Båda ärendena för in text på samma plats i `om-myndigheten.html`, mellan raderna 84 och 86, och ändrar `assets/site.js` (SERVICES och tabelltexten "Uppdaterad 1 oktober 2026" i funktionen `renderTimes`) samt `assets/teckensprak-data.js`, som genereras av `node tools/teckensprak.mjs` och består av en enda rad med ordlistan. Ändringarna i SERVICES avser skilda delar av registret och kan sammanföras. Ändringarna i `om-myndigheten.html`, i tabelltexten och i `assets/teckensprak-data.js` kommer däremot att stå i strid med varandra när den andra begäran om sammanslagning ska bifallas. Den gren vars begäran bifalls sist bör därför, i samband med granskarnas förnyade kontroll enligt 4 § 9 arbetsordningen, uppdateras mot huvudgrenen i ärendets egen gren, varvid rubrikernas ordning enligt iakttagelse 5 kontrolleras och `node tools/teckensprak.mjs` körs på nytt (skrivreglerna punkt 18).

### Befintliga sidor som motsägs

7. **Lottning vid tilldelning.** Enligt avsnittet Jämställdhet och jämlikhet sker "från och med 2026 ... samtlig tilldelning genom lottning" (`om-myndigheten.html`, rad 53). Uppgiften återkommer i handlingsplanen ("Lottning har införts", status Uppnått), i nyheten den 17 oktober 2026 och i svaret på frågan "Kan jag välja vem som bestjäl mig?" på sidan Vanliga frågor (`vanliga-fragor.html`, rad 49). En skälig anpassning avseende "val av tilldelat tillgreppsobjekt" motsäger dessa uppgifter (skrivreglerna punkterna 4 och 5). Texten bör ange hur anpassningen förhåller sig till lottningen, till exempel att anpassningen avser ett objekt som har tilldelats genom lottning. Stycket Skälig anpassning bör därvid länka till `om-myndigheten.html#jamstalldhet`. Motstridigheten har inte berörts i juristens yttrande och bör redovisas överst i föredragningspromemorian om den kvarstår.

8. **Normkritisk översyn av blanketter.** Under Jämställdhet och jämlikhet anges redan att "Samtliga blanketter har granskats ur ett jämställdhetsperspektiv" (rad 69). Avsnittet Terminologi skulle föra in en andra uppgift om att samtliga blanketter har granskats, under en annan rubrik. Vidare innehåller den gemensamma blankettmallen (`assets/site.js`, funktionen `blankett`) och samtliga poster i SERVICES och BLANKETT_RUTOR varken ordet *handikapp* eller ordet *funktionshinder*. Uppgiften att ordet *funktionshinder* förekommer på samtliga blanketter kan inte uppfyllas utan ändring av blankettmallen. Webbredaktören instämmer i att avsnittet utgår (juristens iakttagelserna 10 och 11). Behålls en uppgift om terminologin bör den föras in som ett tillägg under den befintliga rubriken Normkritisk översyn av blanketter och inte som en egen rubrik.

9. **Den bestulna sidan.** Den tillförordnade generaltjuvdirektören har angett att den bestulna sidan inte berörs (TM 2026/1211-3, Allmänna synpunkter punkt 2). Sidan Har du blivit bestulen? och avsnittet För dig som blivit bestulen på sidan Vanliga frågor bör därför inte länka till avsnittet. Frågan i iakttagelse 7 löses i avsnittet Funktionsrätt i tillgreppsverksamheten och förutsätter inte att svaret på sidan Vanliga frågor ändras.

### Länkar i avsnittet

10. **Blankettreferenser.** Hänvisningarna ska enligt skrivreglerna punkt 14 ges formen "blankett TMV 110" med länk till `tjanst.html?id=110` och "blankett TMV 807" med länk till `tjanst.html?id=807` (juristens iakttagelse 8). Länkarna fungerar först när posterna i SERVICES har lagts in. Dessförinnan visar blankettsidan "E-tjänsten kunde inte hittas". Posterna och länkarna ska därför föras in i samma ändring.

11. **Ändringsförslag 4.2 och 4.4.** Länkmålen `tjanst.html?id=803` (Tillgreppskalendern) och `tjanst.html?id=910` (Begär hjälp att fylla i blankett) finns. Hänvisningen till TMV 910 överensstämmer med den upplysning om bilaga TMV 910 som redan visas i del J på samtliga blanketter. Förslagen tillstyrks från webbplatsens synpunkt, i formen "blankett TMV nnn" med länk.

12. **Myndighetsinstruktionen.** Paragraferna har ankare i formen `myndighetsinstruktion.html#p1`–`#p24`. Förs hänvisningar till 3 eller 4 § in (ändringsförslag 4.1 och 4.3, juristens iakttagelse 6) bör de länkas till `#p3` respektive `#p4`, med länktext i formen "3 § TJUVFS 2026:404", i den form som används på sidan Döda brevlådor. Ankarna har kontrollerats och finns.

13. **Externa länkar.** FN:s konvention om rättigheter för personer med funktionsnedsättning och Boverkets byggregler bör inte länkas. Hänvisningen till Boverkets byggregler bör enligt juristens iakttagelse 14 utgå.

14. **Handläggningstid i löptext.** Stycket Skälig anpassning anger handläggningstiden 22 månader. Handläggningstiden visas även på blankettsidan och på sidan Handläggningstider, som båda hämtar uppgiften från SERVICES. En uppgift i löptexten på sidan Om myndigheten uppdateras inte när posten i SERVICES ändras, varvid uppgifterna kan komma att motsäga varandra (skrivreglerna punkt 4). Meningen bör utgå, och läsaren hänvisas till blankettsidan. Av samma skäl bör upplysningen om att tillgreppet ska genomföras under handläggningstiden, om den behålls (juristens iakttagelse 7), stå endast i blankettens löptext.

### Blanketterna TMV 110 och TMV 807 i `assets/site.js`

15. **Ny post för TMV 110.** Blankettnummer 110 är ledigt. Posten förs in i kategorin `tillstand`, omedelbart efter posten för TMV 109:

    `{ id: '110', cat: 'tillstand', title: 'Ansök om skälig anpassning av tillgrepp', time: '...', desc: '...', extra: '<p>...</p>' }`

    På blankettsidan visas rutan för kategorin `tillstand` (GOOD_TO_KNOW), som avser tillstånd enligt andra myndigheters regelverk. Rutan är förenlig med blanketten. Rutan Relaterat visar TMV 101, 202, 103 och 104. Hänvisningen till tillgreppskalendern i löptexten bör länkas till `tjanst.html?id=803`.

16. **Ny post för TMV 807.** Blankettnummer 807 är ledigt. Posten förs in i kategorin `ovrigt`, omedelbart efter posten för TMV 806 och före TMV 910. Hänvisningen "enligt TMV 110" i löptexten bör ges formen `<a href="tjanst.html?id=110">blankett TMV 110</a>`. Rutan Relaterat på blankettsidan visar de fyra första övriga posterna i kategorin (TMV 801–804) och omfattar därmed inte TMV 110. Länken i löptexten är därför den enda förbindelsen mellan blanketterna och bör inte utgå.

17. **Handläggningstider.** Egenskapen `time` är obligatorisk i SERVICES och visas på blankettsidan, på den utskrivna blanketten och på sidan Handläggningstider. Handläggningstiderna för båda blanketterna har inte godkänts (TM 2026/1211-3, Ej godkänt punkterna 3 och 4). Posterna kan därför inte föras in i slutlig lydelse förrän handläggningstiderna har godkänts. Värdet `–` döljer blanketten på sidan Handläggningstider men visar "Handläggningstid –" på blankettsidan och bör inte användas. När posterna förs in bör tabelltexten "Uppdaterad 1 oktober 2026" ändras till dagen för ändringen, se iakttagelse 6.

18. **Särskilda uppgifter (del G).** Förslaget innehåller inga särskilda uppgifter, varför del G på båda blanketterna anger att den inte ska fyllas i. Sökanden kan därmed ange vilken anpassning som avses, tidpunkt eller val av tilldelat tillgreppsobjekt, endast i fritextrutan Ärendet avser i del B. Handläggaren bör överväga en post i BLANKETT_RUTOR för TMV 110 med kryssrutor för de två slagen av anpassning, och för TMV 807 ett fält för diarienummer för beslutet om skälig anpassning. Fält av typerna `short` och `text` får vardera två bilagor i bilageregistret. Antalet bilagor beräknas automatiskt.

19. **Ingen e-tjänst.** Posterna saknar egenskapen `start`, varför blankettsidorna visar upplysningen att e-tjänsten ännu inte finns. Detta överensstämmer med uppgiften "Ingen e-tjänst".

### Övrigt

20. **Nyhet.** Förslaget innehåller ingen post i NEWS. Någon nyhet förutsätts inte för att avsnittet ska kunna publiceras. Webbredaktören har ingen erinran.

21. **Meny och startsida.** Ingen sida i menyn (NAV) behöver ändras. Urvalet av e-tjänster på startsidan (`index.html`, `data-ids`) behöver inte ändras.

22. **Tilltal på blankettsidan.** Blankettsidorna skapas av den gemensamma funktionen `renderService`, vars mellanrubrik "Det här behöver du" och vissa rubriker i GOOD_TO_KNOW, bland dem "Viktigt att veta innan du ansöker" för kategorin `tillstand`, innehåller tilltal med "du". Förhållandet gäller samtliga blankettsidor och bör beredas som ett eget ärende (skrivreglerna punkt 11).

23. **Grenens innehåll.** Grenen `arende/TM-2026-1211` innehåller, utöver ärendets akt, ändringar i `.diarium/diarium.md` och handlingar i TM 2026/1201. Enligt 6 § arbetsordningen ändras diariet inte i ärendets gren. Bifalls begäran om sammanslagning i grenens nuvarande skick förs även dessa ändringar in. Frågan överlämnas till registratorn och kommunikatören.

## Ställningstagande

Webbredaktören avstyrker förslaget i dess nuvarande lydelse och återremitterar ärendet till handläggaren enligt 4 § 5 arbetsordningen.

Stycket Skälig anpassning motsäger de uppgifter om lottning som myndigheten har offentliggjort på sidan Om myndigheten, på sidan Vanliga frågor och i nyheten den 17 oktober 2026 (iakttagelse 7). Avsnittet Terminologi motsäger blankettmallen och den befintliga rubriken Normkritisk översyn av blanketter (iakttagelse 8). Posterna för TMV 110 och TMV 807 kan inte föras in i SERVICES förrän handläggningstiderna har godkänts (iakttagelse 17).

I tjänsteskrivelsen i version 2 bör avsnittet placeras på `om-myndigheten.html` som `<h2 id="funktionsratt">Funktionsrätt i tillgreppsverksamheten</h2>`, omedelbart efter Jämställdhet och jämlikhet och före Tjuvombudsmannen, utan hänvisning till rubriken i TM 2026/1210. Ändringen omfattar `om-myndigheten.html`, `assets/site.js` (SERVICES och tabelltexten i `renderTimes`) och `assets/teckensprak-data.js`. Hänvisningar till blanketter ges formen "blankett TMV nnn" med länk till `tjanst.html?id=nnn`, och hänvisningar till instruktionen länkas till `myndighetsinstruktion.html#pN`. Av ändringsförslagen under punkt 4 i tjänsteskrivelsen tillstyrks punkterna 4.2 och 4.4 från webbplatsens synpunkt. Om iakttagelse 7 kvarstår bör den redovisas överst i föredragningspromemorian.

Forsberg
Webbredaktör
