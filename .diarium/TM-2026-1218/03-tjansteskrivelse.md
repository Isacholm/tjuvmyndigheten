# Tjänsteskrivelse

Dnr: TM 2026/1218-3
Datum: 2026-12-21
Ärendemening: Utlämnande av allmänna handlingar och maskning av uppgifter

## 1. Förslag

Myndigheten inför en ny blankett, Begär utlämnande av allmän handling (TMV 808), i kategorin Övriga e-tjänster. Numret är ledigt och följer serieindelningen för övriga tjänster (TMV 801–807). Bilagenumret TMV 910 berörs inte. Ingen e-tjänst inrättas; blanketten skrivs ut från e-tjänstens sida. Inga webbplatsfiler ändras i denna gren.

Handläggningstid: 14 månader.

Kort beskrivning: Begäran om att få ta del av en allmän handling som förvaras hos Tjuvmyndigheten.

Löptext (`extra`):

> Begäran ges in på blankett TMV 808 och lämnas i någon av myndighetens döda brevlådor eller via myndighetens e-tjänster enligt 12 § TJUVFS 2026:404. Begäran handläggs skyndsamt. Myndigheten kan inte bekräfta att en begäran har inkommit förrän den döda brevlådan har tömts.

> Begäran kan avse en stöldgodsdeklaration som har getts in enligt 10 § TJUVFS 2026:404. Utlämnandet avser endast handlingen. Den deklarerade egendomen lämnas inte ut, eftersom deklarationen inte innebär att egendomen överlämnas till myndigheten (11 §) och myndigheten inte befattar sig med tillgripen egendom (5 §).

> Uppgifter som inte lämnas ut maskeras. Maskningen görs i en kopia som därefter framställs på nytt i myndighetsläsbart format, så att de maskerade uppgifterna inte kan återställas ur den utlämnade handlingen. Den ursprungliga handlingen ändras inte. Maskning sker för hand, varför handläggningstiden inte kan förkortas.

> Handlingar som har gallrats kan inte lämnas ut. Några beslut om gallring har, i den mån det har kunnat utrönas, inte fattats.

Särskilda uppgifter (del G, `BLANKETT_RUTOR[808]`):

1. `['Handling som begäran avser', 'text', 'Handlingen bör anges så noggrant som möjligt, till exempel med diarienummer och aktbilaga.']`
2. `['Diarienummer, om känt', 'short']`
3. `['Avser begäran stöldgodsdeklaration (TMV 301)?', 'check', ['Ja', 'Nej']]`
4. `['Önskad form', 'check', ['Kopia i myndighetsläsbart format', 'Läsning i en död brevlåda']]`
5. `['Godtas att uppgifter maskeras?', 'check', ['Ja', 'Nej, beslut begärs om de uppgifter som inte lämnas ut']]`

## 2. Berörda filer och prövning

Vid genomförandet berörs endast `assets/site.js` (ny post i `SERVICES` efter TMV 807 och ny post i `BLANKETT_RUTOR`). Därefter körs `node tools/teckensprak.mjs`. Prövning sker genom att `tjanst.html?id=808` öppnas och blanketten skrivs ut i lägena Lättläst, Lyssna och Teckenspråk. Inga externa tjänster eller beroenden införs.

## 3. Överväganden

1. Förslaget behandlar förfarandet och inte den nämnd eller de enskilda som berörs av det uppslag som anges i bevakningsnotisen (aktbilaga 1). Uppslagets källa omnämns inte på webbplatsen (9 § arbetsordningen).
2. Instruktionen innehåller inga bestämmelser om sekretess eller gallring. Löptexten anger därför inte att uppgifter i stöldgodsdeklarationen skyddas enligt 11 §, eftersom paragrafen endast avser att egendomen inte överlämnas. Uppgiften om gallring lämnas med förbehåll enligt skrivreglerna punkt 8.
3. Maskningsstycket är utformat så att maskerade uppgifter inte kan återställas, vilket är den brist som uppslaget avser.
4. Varje stycke innehåller högst en upplysning om myndighetens begränsningar, placerad sist (skrivreglerna punkt 2). Stycket om stöldgodsdeklaration avslutas med att egendomen inte lämnas ut, vilket räknas som styckets enda förbehåll.
5. Svaret "Läsning i en död brevlåda" förutsätter att 12 § läses så att döda brevlådor även får användas för handlingar från myndigheten. Juristen bör pröva detta.

## 4. Uppgifter som inte har godkänts

1. Blankettnumret TMV 808 och kategorin Övriga e-tjänster.
2. Handläggningstiden 14 månader och uppgiften att begäran handläggs skyndsamt.
3. Uppgiften att maskning sker för hand.
4. Uppgiften att några beslut om gallring inte har fattats.
5. Svarsalternativet "Läsning i en död brevlåda" i del G.
6. Eventuell uppgift om överklagande enligt 22 § TJUVFS 2026:404 av beslut att inte lämna ut en handling, som inte har tagits med i förslaget.

Lundgren
Systemutvecklare
