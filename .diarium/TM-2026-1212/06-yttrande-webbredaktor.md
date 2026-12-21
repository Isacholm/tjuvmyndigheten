# Yttrande

Dnr: TM 2026/1212-6
Datum: 2026-12-16
Ärendemening: Uppdrag att publicera nyhet om myndighetens förstärkning med tretton befattningshavare
Avser: Tjänsteskrivelse (TM 2026/1212-3)

Förslaget har prövats mot webbplatsens uppbyggnad i dess nuvarande lydelse på huvudgrenen: registret NEWS och funktionerna `renderNews` och `renderNewsArticles` i `assets/site.js`, sidorna Nyheter (`nyheter.html`), Startsida (`index.html`) och Om myndigheten (`om-myndigheten.html`), registret SERVICES samt `tools/teckensprak.mjs`. Prövningen omfattar även förhållandet till de samtidigt beredda ärendena TM 2026/1210 och TM 2026/1211. Juristens och språkgranskarens yttranden (TM 2026/1212-4 och TM 2026/1212-5) har beaktats. Innehållsliga frågor som har prövats av juristen och språkgranskaren prövas inte på nytt.

## Iakttagelser

### Posten i NEWS

1. **Fält.** Posten innehåller fälten `date`, `type`, `title` och `body`, vilket överensstämmer med befintliga poster. Fältet `type` visas av `renderNewsArticles` före datumet, i formen "Pressmeddelande | 21 december 2026". Saknas fältet visas "Nyhet". Typen Pressmeddelande överensstämmer med posterna den 22 och 23 oktober 2026, som också innehåller citat från den tillförordnade generaltjuvdirektören.

2. **Id och ankare.** Registret har inget särskilt id-fält. `renderNewsArticles` ger varje nyhet id-attributet `id="ÅÅÅÅ-MM-DD"` efter fältet `date`, och `renderNews` länkar från startsidan till `nyheter.html#ÅÅÅÅ-MM-DD`. Tjänsteskrivelsens beskrivning är därmed riktig. Två poster med samma datum ger samma id, varvid länken från startsidan till den senare posten leder till den förra. Datumet 2026-12-21 förekommer inte i NEWS i dag.

3. **Datum.** Den 21 december 2026 är en måndag och sammanfaller med en ordinarie körning. Datumet har inte godkänts (tjänsteskrivelsen avsnitt 5 punkt 3) och bör, i enlighet med juristens iakttagelse 4, inte vara tidigare än dagen för sammanslagningen i TM 2026/1201. Om beslut fattas efter årsskiftet är språkgranskarens lydelse "i december 2026" (TM 2026/1212-5, iakttagelse 1) förenlig med ett datum i januari 2027.

4. **Ordning.** Funktionerna sorterar inte posterna, utan visar dem i den ordning de står i registret. Posten ska därför föras in först i NEWS, före posten daterad 2026-10-23, i enlighet med tjänsteskrivelsen. Publiceras även pressmeddelandet i TM 2026/1210 ska posterna stå i fallande datumordning.

5. **Hänvisning till TM 2026/1211.** Tjänsteskrivelsen avsnitt 3 anger att datumet inte får sammanfalla med de pressmeddelanden som bereds i TM 2026/1210 och TM 2026/1211. TM 2026/1211 innehåller ingen post i NEWS (TM 2026/1211-6, iakttagelse 20). Hänvisningen bör i den reviderade tjänsteskrivelsen avse endast TM 2026/1210.

6. **Kodens form.** Fältet `body` inleds med `<p>`, varför `renderNewsArticles` återger texten som HTML utan att omsluta den med ett ytterligare stycke. Texten står mellan grava accenter, i likhet med posterna den 22 och 23 oktober 2026, och innehåller varken grava accenter eller teckenföljden `${`. Indraget följer befintliga poster. Posten kan föras in utan ändring av funktionerna.

7. **Startsidan.** Startsidan visar de fyra första posterna i NEWS (`data-limit="4"`) och återger endast datum och rubrik. När posten förs in upphör nyheten den 17 oktober 2026 att visas på startsidan. Publiceras även pressmeddelandet i TM 2026/1210 upphör därutöver nyheten den 20 oktober 2026 att visas där. Nyheterna finns kvar på sidan Nyheter. Någon åtgärd behövs inte.

### Listor och fotnoter

8. **Förteckningen.** En punktlista (`ul`) kan föras in i `body` och visas med webbplatsens allmänna uppställning för listor i huvudinnehållet. Någon särskild formatering för listor i nyheter finns inte och behövs inte. Uppställningen med inledande befattning i `strong` överensstämmer med listorna på sidan Döda brevlådor. Förteckningen blir den första punktlistan i en nyhet. Stryks efternamnen enligt språkgranskarens iakttagelse 3 inleds varje punkt med `<strong>Omvärldsbevakare.</strong>` och så vidare. Uppställningen påverkas inte i övrigt.

9. **Fotnoter på webbplatsen.** Tjänsteskrivelsen avsnitt 4 anger att fotnoter inte förekommer tidigare på webbplatsen. Uppgiften är inte riktig. Tabell 4.2b på sidan Om myndigheten (`assets/statistik.js`) har noter markerade med tecknen ¹–³, ställda i ett stycke med radbrytning (`<br>`) mellan noterna. Fotnoter har däremot inte tidigare förekommit i en nyhet. Uppgiften bör rättas i den reviderade tjänsteskrivelsen.

10. **Fotnoternas uppställning.** Den föreslagna uppställningen, med markering i `<sup>` och fotnoterna i ett avslutande stycke med `<small>` och `<br>`, kan återges av befintlig kod. Uppställningen motsvarar noterna till tabell 4.2b, med den skillnaden att markeringen görs med siffra i `<sup>` i stället för med upphöjda tecken. Valet prövas av tillgänglighetssamordnaren. Fotnoterna numreras inom varje nyhet. Sedan fotnot 1 har strukits enligt juristens iakttagelse 5 numreras fotnoterna 1 och 2, både i texten och i fotnotsstycket, enligt språkgranskarens iakttagelse 8. Fotnotsstycket bör stå sist i nyheten.

### Länkar

11. **Blankett TMV 101.** Länkmålet `tjanst.html?id=101` finns i SERVICES (Ansök om inbrottstillstånd, handläggningstid 14–22 månader). Hänvisningen har formen "blankett TMV 101" med länk (skrivreglerna punkt 14). Språkgranskarens lydelse med hänvisningen inom parentes (TM 2026/1212-5, iakttagelse 10) tillstyrks från webbplatsens synpunkt. Länktextens omfattning prövas av tillgänglighetssamordnaren.

12. **Lediga jobb.** Sidan Om myndigheten har avsnittet Lediga jobb (`om-myndigheten.html#jobb`) med uppgiften att myndigheten söker 340 handläggare till Inbrottskön. Det sista stycket i nyheten bör hänga samman med det avsnittet. Orden "rekrytering av handläggare till Inbrottskön" bör länkas till `om-myndigheten.html#jobb`, i överensstämmelse med nyheten den 17 oktober 2026, som länkar till `om-myndigheten.html#jamstalldhet`.

13. **Myndighetsinstruktionen.** Förteckningen hänvisar i punkten om juristen till TJUVFS 2026:404 utan paragraf. Hänvisningen kan länkas till `myndighetsinstruktion.html`, i överensstämmelse med förteckningen över styrdokument på sidan Om myndigheten. Länken behövs inte för att nyheten ska kunna publiceras.

14. **Övriga länkar.** Nyheten innehåller inga andra interna eller externa länkar. Avsnittet Organisation på sidan Om myndigheten har ankaret `#organisation`. En länk dit behövs inte, då nyheten inte ändrar uppgifterna i avsnittet.

### Filer som ändras

15. **Ändrade filer.** Ändringen omfattar `assets/site.js` (posten i NEWS) och `assets/teckensprak-data.js`, som genereras av `node tools/teckensprak.mjs` (skrivreglerna punkt 18). Tjänsteskrivelsens uppgift att inga andra sidor påverkas bör kompletteras med den genererade filen. `nyheter.html` och `index.html` ändras inte, då innehållet skapas av `renderNewsArticles` och `renderNews`. Ingen ny menypost behövs, och NAV, SERVICES och `om-myndigheten.html` ändras inte.

16. **Samtidiga ändringar i samma filer.** TM 2026/1210 för in ett pressmeddelande på samma plats i NEWS, först i registret, och ändrar `assets/teckensprak-data.js`, som består av en enda rad med ordlistan. Ändringarna kommer att stå i strid med varandra när den andra begäran om sammanslagning ska bifallas. Den gren vars begäran bifalls sist bör, i samband med granskarnas förnyade kontroll enligt 4 § 9 arbetsordningen, uppdateras mot huvudgrenen i ärendets egen gren. Därvid bör posternas datumordning enligt iakttagelse 4 kontrolleras och `node tools/teckensprak.mjs` köras på nytt.

### Befintliga uppgifter på webbplatsen

17. **Om myndigheten, Organisation.** Avsnittet anger att myndigheten leds av en generaltjuvdirektör, att tjänsten är vakant och upprätthålls av en tillförordnad generaltjuvdirektör, att myndigheten har cirka 40 anställda som fullgör sina arbetsuppgifter på distans och i mörker samt att verksamheten är organiserad i tre avdelningar. Med juristens ändring enligt iakttagelse 5 motsägs ingen av dessa uppgifter. Avsnittet behöver inte ändras.

18. **Om myndigheten, Lediga jobb.** Avsnittet anger att myndigheten "för närvarande" söker 340 handläggare till Inbrottskön och att handläggningstiden är 14–22 månader. Språkgranskarens lydelse av fotnot 2 överensstämmer med avsnittet.

19. **Tidigare nyheter.** Nyheten den 2 oktober 2026 om handläggningstiden för inbrottstillstånd och nyheten den 12 september 2026 om byte av lås på huvudkontoret motsägs inte (juristens iakttagelser 8 och 11). Nyheten den 22 oktober 2026 anger att uppläsningen av startsidan i läget Lyssna tar cirka 15 minuter. Startsidan återger endast rubriken, som ersätter en annan rubrik, och uppgiften påverkas inte i någon betydande grad.

20. **Metadata.** Sidan Nyheter har fullständig titel, beskrivning, `og:title`, `og:description` och `og:image`. Enskilda nyheter har ingen egen metadata. Någon ändring behövs inte.

21. **Sidan Nyheter.** Sidans ingress anger att nyheterna visas "i kronologisk ordning", medan de visas med den senaste först. Förhållandet finns redan på webbplatsen och påverkas inte av förslaget. Det bör, om det ska åtgärdas, beredas som ett eget ärende.

## Ställningstagande

Webbredaktören tillstyrker förslaget med ändringar.

Posten förs in först i NEWS i `assets/site.js`, före posten daterad 2026-10-23, med ett datum som inte sammanfaller med datumet för en annan post och som inte är tidigare än sammanslagningen i TM 2026/1201. Ändringen omfattar `assets/site.js` och `assets/teckensprak-data.js`. I den reviderade tjänsteskrivelsen bör iakttagelserna 5, 9, 10, 12 och 15 beaktas. Iakttagelse 16 beaktas i samband med granskarnas förnyade kontroll enligt 4 § 9 arbetsordningen.

Forsberg
Webbredaktör
