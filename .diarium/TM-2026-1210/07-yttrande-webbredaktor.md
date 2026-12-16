# Yttrande

Dnr TM 2026/1210-7
Datum: 2026-12-16
Avser: Tjänsteskrivelse, version 1 (TM 2026/1210-2)
Ärendemening: Myndighetens miljöarbete och uppdrag att främja stöld av fossilfria färdmedel

## Prövningens omfattning

Förslaget har prövats mot webbplatsens uppbyggnad i dess nuvarande lydelse på huvudgrenen: sidan Om myndigheten (`om-myndigheten.html`), registren NAV, SERVICES, NEWS, GOOD_TO_KNOW och BLANKETT_RUTOR samt funktionerna för blankettsida, blankettförteckning, handläggningstider och bilageregister i `assets/site.js`, `assets/statistik.js`, sidorna Arbeta som tjuv, Döda brevlådor, Nyheter och Handläggningstider, e-tjänsten för stöldgodsdeklaration (`assets/deklaration.js`) samt myndighetsinstruktionen (`myndighetsinstruktion.html`). Prövningen omfattar även förhållandet till det samtidigt beredda ärendet TM 2026/1211. Hänsyn har tagits till den tillförordnade generaltjuvdirektörens synpunkter (TM 2026/1210-3) och till statistikerns och juristens yttranden (TM 2026/1210-4 och TM 2026/1210-5). Innehållsliga frågor som redan har prövats av statistikern och juristen prövas inte på nytt.

## Iakttagelser

### Placering på sidan Om myndigheten

1. **Sida, rubriknivå och ankare.** Avsnittet placeras på `om-myndigheten.html` som en rubrik på nivå 2, `<h2 id="miljoarbete">Miljöarbete</h2>`. Ankaret följer sidans mönster, där rubriker på nivå 2 har ankare utan å, ä och ö (`jamstalldhet`, `tjuvombudsmannen`). Underrubrikerna Miljömål, Prioriterade områden och Energieffektiv tillgreppsverksamhet anges på nivå 3 utan ankare, i överensstämmelse med underrubrikerna under Jämställdhet och jämlikhet. Rubriken Energieffektiv tillgreppsverksamhet är utformad som substantiv (skrivreglerna punkt 12).

2. **Plats på sidan.** Avsnittet placeras efter avsnittet Jämställdhet och jämlikhet, som avslutas med stycket "Arbetet följs upp av en arbetsgrupp ..." (rad 84), och omedelbart före `<h2 id="tjuvombudsmannen">` (rad 86). Placeringen bör i tjänsteskrivelsen anges i förhållande till befintliga rubriker, det vill säga "omedelbart före Tjuvombudsmannen". Den nuvarande lydelsen "och efter en eventuell rubrik om funktionsrätt" hänvisar till en rubrik som inte finns på webbplatsen. Se även iakttagelse 20.

3. **Tabellens uppställning.** Miljömålstabellen bör ställas upp som handlingsplanen för jämställdhetsintegrering på samma sida: `<div class="table-wrap"><table>` med tabellhuvud och tabelltexten i `<caption>`, som visas under tabellen. Uppställningen förutsätter inga ändringar i funktionerna för lägena Lättläst, Lyssna och Teckenspråk. Frågan prövas i övrigt av tillgänglighetssamordnaren.

4. **Fotnotens numrering.** På samma sida återges tabell 4.2b (`assets/statistik.js`), vars noter numreras ¹–³. Fotnot 1 i avsnittet Miljöarbete blir därmed den andra fotnoten med beteckningen ¹ på sidan. Fotnoten bör placeras sist under rubriken Prioriterade områden, omedelbart efter stycket om åtgärder som inte omfattas, så att det framgår att den hör till avsnittet. Numreringen kan behållas.

5. **Länk från avsnittet till pressmeddelandet.** Avsnittet Samverkan med andra myndigheter avslutas med en länk till sitt pressmeddelande (`nyheter.html#2026-10-23`). Om pressmeddelandet publiceras bör avsnittet Miljöarbete på motsvarande sätt avslutas med "Läs pressmeddelandet", med länk till `nyheter.html#ÅÅÅÅ-MM-DD`.

6. **Styrdokument.** Förteckningen över styrdokument i sidans högerspalt upptar endast Regleringsbrev 2026 (juristens iakttagelse 5). Avsnittet förutsätter inte att förteckningen ändras. Om handläggaren föreslår att regleringsbrevet för budgetåret 2011 förs in bör det ske i samma form som övriga poster, utan länk. Webbredaktören har ingen erinran mot att förteckningen lämnas oförändrad.

7. **Metadata och delningsbild.** Sidans titel, beskrivning, `og:title`, `og:description` och `og:image` är fullständiga. Beskrivningen "Om Tjuvmyndighetens uppdrag, organisation och statistik" omfattar avsnittet. Någon ändring behövs inte.

### Länkar i avsnittet

8. **Blankett TMV 304.** Hänvisningen ska enligt skrivreglerna punkt 14 ges formen "blankett TMV 304" med länk till `tjanst.html?id=304`, till exempel `... kan begäras på <a href="tjanst.html?id=304">blankett TMV 304</a> Begär avdrag för tätningsmaterial.` Ändringsförslag 4.10 tillstyrks. Länken fungerar först när posten i SERVICES har lagts in (iakttagelse 13). Dessförinnan visar `tjanst.html?id=304` sidan "E-tjänsten kunde inte hittas". Posten och länken ska därför föras in i samma ändring.

9. **Ändringsförslag 4.2, 4.4 och 4.8.** Länkmålen finns: `tjanst.html?id=302` (Begär avdrag för kofot), `tjanst.html?id=301` (Lämna stöldgodsdeklaration), `tjanst.html?id=106` (Ansök om nattligt verksamhetstillstånd) och `tjanst.html?id=803` (Tillgreppskalendern). Länkar i tabellceller är förenliga med sidans uppbyggnad. Hänvisningarna bör ges formen "blankett TMV nnn". Förslagen tillstyrks från webbplatsens synpunkt. För raden om digitala stöldgodsdeklarationer bör länken avse blankettsidan `tjanst.html?id=301` och inte e-tjänsten `stoldgodsdeklaration.html`, då e-tjänsten är stängd.

10. **Döda brevlådor.** Upplysningen om miljömärkt krita avser kritstreck vid döda brevlådor. Uppgiften att krita tillhandahålls i vitt, blått och rött överensstämmer med kontrollfrågan "Har kritstreck förberetts?" i samtliga blanketter (`assets/site.js`, funktionen `blankett`). Ordet "döda brevlådor" bör länkas till `doda-brevlador.html`, i överensstämmelse med övriga sidor.

11. **Myndighetsinstruktionen.** Paragraferna har ankare i formen `myndighetsinstruktion.html#p1`–`#p24`. Hänvisningar som föreslås i ärendet bör länkas i den form som används på sidan Döda brevlådor, med länktext i formen "2 § TJUVFS 2026:404" (skrivreglerna punkt 7). Det gäller 2 § (`#p2`, ändringsförslag 4.1), 1 § (`#p1`, juristens iakttagelse 3), 3 § (`#p3`, juristens iakttagelse 18) och 21 § (`#p21`, juristens iakttagelse 10), i den mån hänvisningarna förs in. Ankarna har kontrollerats och finns.

12. **Förfaranden utan blankett.** Under Prioriterade områden omnämns certifiering, klimatdeklaration och klimatkompensation. Någon blankett finns inte för dessa, och förfarandena har inte inrättats. Någon ny blankett behövs därför inte för närvarande (skrivreglerna punkt 14). När ett förfarande inrättas bör blankett föreslås i ett eget ärende.

### Blankett TMV 304 i `assets/site.js`

13. **Ny post i SERVICES.** Blankettnummer 304 är ledigt. Posten bör föras in i kategorin `deklaration`, omedelbart efter posten för TMV 303, så att blanketterna 301–304 visas i nummerordning i blankettförteckningen:

    `{ id: '304', cat: 'deklaration', title: 'Begär avdrag för tätningsmaterial', time: '7–9 månader', desc: 'Avdrag för material som nyttjas för att täta dörr eller fönster efter tillträde.', extra: '<p>...</p>' }`

    Posten saknar egenskapen `start`, varför blankettsidan visar upplysningen att e-tjänsten ännu inte finns. Detta överensstämmer med uppgiften "Ingen e-tjänst". Blankettförteckningen, sidan Handläggningstider och bilageregistret uppdateras automatiskt. Rutan Relaterat på blankettsidorna i kategorin visar de fyra första övriga posterna i kategorin. På sidan för TMV 301 ersätts därmed TMV 505 av TMV 304. Någon åtgärd behövs inte.

14. **Löptext.** Hänvisningen "stöldgodsdeklarationen (TMV 301)" i löptexten bör ges formen `<a href="tjanst.html?id=301">blankett TMV 301</a>` (skrivreglerna punkt 14). Om juristens förslag om ingivande som bilaga (juristens iakttagelse 24) godtas, förs meningen in i samma `extra`.

15. **Särskilda uppgifter (del G).** Fälten förs in i BLANKETT_RUTOR under nyckeln `304`, i formen `[etikett, typ, hjälptext eller svarsalternativ]`: Materialslag (`check`, Kartong, Tejp), Tätad yta, m² (`short`), Adress där materialet monterades (`text`), Förhindrad värmeförlust, kWh (`short`) och Fastighetsägaren har underrättats (`check`, Nej). En kryssruta med ett enda svarsalternativ återges tekniskt utan hinder. Fält av typerna `short` och `text` utgör fritextrutor och får vardera två bilagor (a och b) i bilageregistret. Antalet bilagor på bilageregistret och på sidan över tappade bord beräknas automatiskt.

16. **Upplysningsrutan för kategorin.** På blankettsidan visas rutan för kategorin `deklaration` (GOOD_TO_KNOW), som avser stöldgodsdeklarationen. Rutan kan inte anpassas för en enskild blankett utan ändring av funktionen `renderService`. Godtas juristens förslag att TMV 304 ges in som bilaga till stöldgodsdeklarationen är rutans lydelse förenlig med blanketten. I annat fall bör frågan beaktas av juristen (juristens iakttagelse 24).

17. **Handläggningstider.** Tabelltexten på sidan Handläggningstider anger "Uppdaterad 1 oktober 2026" (`assets/site.js`, funktionen `renderTimes`). När TMV 304 förs in i tabellen bör datumet ändras till dagen för ändringen. Även TM 2026/1211 för in nya handläggningstider, se iakttagelse 21.

### Pressmeddelandet

18. **Ny post i NEWS.** Pressmeddelandet förs in först i NEWS, då posterna visas i den ordning de förs in och sidan Nyheter och startsidan förutsätter att den senaste posten står först:

    ``{ date: 'ÅÅÅÅ-MM-DD', type: 'Pressmeddelande', title: 'Tjuvmyndigheten påbörjar sitt miljöarbete', body: `<p>...</p>` }``

    Meningen "Läs mer om myndighetens miljöarbete." bör länkas till `om-myndigheten.html#miljoarbete`, i överensstämmelse med nyheten den 17 oktober 2026. Pressmeddelandet visas även på startsidan, som återger de fyra senaste posterna.

19. **Datum och ankare.** Datumet utgör nyhetens ankare på sidan Nyheter (`nyheter.html#ÅÅÅÅ-MM-DD`). Två poster med samma datum ger samma ankare, varvid länkar till den senare posten leder till den förra. Datumet bör därför inte sammanfalla med datumet för en annan post. Datumet har inte godkänts (TM 2026/1210-3, Ej godkänt punkt 4) och bör enligt juristens iakttagelse 28 inte vara tidigare än beslutsdagen.

### Förhållandet till TM 2026/1211

20. **Inbördes ordning.** TM 2026/1211 föreslår rubriken Funktionsrätt i tillgreppsverksamheten på samma sida, och juristen föreslår där placering efter Jämställdhet och jämlikhet och före Tjuvombudsmannen (TM 2026/1211-4, iakttagelse 18). Förslagen är förenliga. Om båda ärendena bifalls blir ordningen Jämställdhet och jämlikhet, Funktionsrätt i tillgreppsverksamheten, Miljöarbete, Tjuvombudsmannen. Funktionsrätten bör stå närmast Jämställdhet och jämlikhet, då båda avser likvärdiga villkor enligt 2 och 3 §§ TJUVFS 2026:404, medan miljöarbetet avser ett särskilt uppdrag. Bifalls endast ett av ärendena hamnar rubriken på samma plats, omedelbart efter Jämställdhet och jämlikhet. Den inbördes ordningen har inte godkänts (TM 2026/1211-3, Ej godkänt punkt 2) och bör redovisas i föredragningspromemorian som en uppgift som ännu inte har godkänts.

21. **Samtidiga ändringar i samma filer.** Båda ärendena för in text på samma plats i `om-myndigheten.html`, mellan raderna 84 och 86, och ändrar `assets/site.js` (SERVICES och tabelltexten i `renderTimes`) samt `assets/teckensprak-data.js`, som genereras av `node tools/teckensprak.mjs` och består av en enda rad med ordlistan. Ändringarna i SERVICES avser skilda delar av registret och kan sammanföras. Ändringarna i `om-myndigheten.html`, i tabelltexten och i `assets/teckensprak-data.js` kommer däremot att stå i strid med varandra när den andra begäran om sammanslagning ska bifallas. Den gren vars begäran bifalls sist bör därför, i samband med granskarnas förnyade kontroll enligt 4 § 9 arbetsordningen, uppdateras mot huvudgrenen i ärendets egen gren. Därvid bör rubrikernas ordning enligt iakttagelse 20 kontrolleras och `node tools/teckensprak.mjs` köras på nytt (skrivreglerna punkt 18).

### Befintliga sidor som motsägs eller bör länka hit

22. **Arbeta som tjuv.** Svaret på frågan "Varför handlägger ni inte tillgrepp av fortskaffningsmedel?" (`arbeta-som-tjuv.html`, rad 54) avslutas med "Frågor om fordon hänvisas till annan myndighet." Uppgiften motsägs av uppdraget, fotnot 1 och rådet om tomgångskörning (juristens iakttagelse 3). Om meningen ska ändras i detta ärende ska `arbeta-som-tjuv.html` föras upp bland de filer som ändras, och ändringen redovisas i föredragningspromemorian.

23. **Blankett TMV 301.** Löptexten för TMV 301 i SERVICES anger "Deklarationen kan ges in digitalt", medan e-tjänsten för stöldgodsdeklaration anger att den är tillfälligt stängd (`assets/deklaration.js`). Motstridigheten finns redan på webbplatsen men berörs av raden Digitala stöldgodsdeklarationer i miljömålstabellen (statistikerns iakttagelse 9 och juristens iakttagelse 15). Behålls raden bör löptexten för TMV 301 bringas i överensstämmelse med e-tjänsten, i detta ärende eller i ett eget ärende.

24. **Övriga sidor.** Ingen sida i menyn (NAV) behöver ändras, och avsnittet förutsätter ingen ny menypost. Sidan Döda brevlådor och blanketterna TMV 302, 106 och 803 behöver inte länka till avsnittet.

### Övrigt

25. **Tilltal på blankettsidan.** Blankettsidan för TMV 304 skapas av den gemensamma funktionen `renderService`. Dess mellanrubrik "Det här behöver du", liksom rubrikerna i GOOD_TO_KNOW för flera kategorier och kategorinamnen "För dig som ..." i CATEGORIES, innehåller tilltal med "du" och "dig". Förhållandet gäller samtliga blankettsidor och bör beredas som ett eget ärende (skrivreglerna punkt 11).

26. **Grenens innehåll.** Grenen `arende/TM-2026-1210` innehåller, utöver ärendets akt, ändringar i `.diarium/diarium.md` och handlingar i TM 2026/1201. Enligt 6 § arbetsordningen ändras diariet inte i ärendets gren. Bifalls begäran om sammanslagning i grenens nuvarande skick förs även dessa ändringar in. Frågan överlämnas till registratorn och kommunikatören.

## Ställningstagande

Webbredaktören tillstyrker förslaget med ändringar.

Avsnittet placeras på `om-myndigheten.html` som `<h2 id="miljoarbete">Miljöarbete</h2>`, omedelbart före Tjuvombudsmannen och, om TM 2026/1211 bifalls, efter Funktionsrätt i tillgreppsverksamheten. Ändringen omfattar `om-myndigheten.html`, `assets/site.js` (SERVICES, BLANKETT_RUTOR, NEWS och tabelltexten i `renderTimes`) och `assets/teckensprak-data.js`, samt `arbeta-som-tjuv.html` om motstridigheten enligt iakttagelse 22 undanröjs i detta ärende. Posterna för TMV 304 och pressmeddelandet förs in i samma ändring som de länkar som hänvisar till dem. Hänvisningar till blanketter ges formen "blankett TMV nnn" med länk till `tjanst.html?id=nnn`, och hänvisningar till instruktionen länkas till `myndighetsinstruktion.html#pN`. Av ändringsförslagen under punkt 4 i tjänsteskrivelsen tillstyrks punkterna 4.2, 4.4, 4.8 och 4.10 från webbplatsens synpunkt.

Ärendet har återremitterats genom statistikerns yttrande (TM 2026/1210-4). Webbredaktören återremitterar inte särskilt, utan förutsätter att iakttagelserna 2, 8, 13, 18, 19, 21 och 22 beaktas i tjänsteskrivelsen i version 2.

Forsberg
Webbredaktör
