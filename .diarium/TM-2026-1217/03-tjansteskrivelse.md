# TM 2026/1217-3 Tjänsteskrivelse

Dnr: TM 2026/1217-3
Datum: 2026-12-21
Ärendemening: Myndighetens ställning enligt lagen (2026:2139) om motståndskraft hos kritiska verksamhetsutövare

## Bakgrund

Lagen (2026:2139) om motståndskraft hos kritiska verksamhetsutövare har utfärdats den 3 december 2026, tillsammans med en tillhörande förordning (2026:2144), enligt bevakningsnotisen (aktbilaga 1). Webbplatsen innehåller i dag ingen uppgift om myndighetens ställning enligt lagen. Någon befintlig sida, blankett eller nyhet behandlar inte frågan.

## Förslag

Följande post förs in först i NEWS i `assets/site.js`. Datum fastställs vid beslut.

```js
  { date: 'ÅÅÅÅ-MM-DD', type: 'Nyhet', title: 'Tjuvmyndigheten inleder bedömning enligt lagen om motståndskraft hos kritiska verksamhetsutövare',
    body: `<p>Tjuvmyndigheten har inlett en bedömning av om myndigheten utgör kritisk verksamhetsutövare enligt lagen (2026:2139) om motståndskraft hos kritiska verksamhetsutövare. Lagen utfärdades den 3 december 2026.</p>
      <p>Bedömningen avser de uppgifter som myndigheten har tilldelats i sin instruktion, däribland tillståndsprövning, registrering och tillsyn inom tillgreppssektorn (1 § TJUVFS 2026:404). Uppgifterna har lämnats i den mån det har kunnat utrönas.</p>
      <p>Inom ramen för bedömningen kartläggs myndighetens förmåga att upprätthålla sin förvaltningsverksamhet vid störningar. Kartläggningen omfattar myndighetens e-tjänster och döda brevlådor (12 § TJUVFS 2026:404) samt myndighetens cirka 40 anställda, vilka fullgör sina arbetsuppgifter på distans och i mörker. Bedömningen omfattar inte tillgreppsverksamhet, då myndigheten inte själv bedriver sådan verksamhet (4 § TJUVFS 2026:404).</p>
      <p>– Myndigheten avser att fullgöra de skyldigheter som kan följa av lagen. Bedömningen genomförs därför i sin helhet innan myndigheten redovisar någon ståndpunkt, säger Tjuvmyndighetens tillförordnade generaltjuvdirektör.</p>
      <p>Ansökningar som ges in under bedömningen handläggs i ordinarie ordning, till exempel ansökningar om inbrottstillstånd (<a href="tjanst.html?id=101">blankett TMV 101</a>). Något datum för bedömningens avslutande har inte fastställts.</p>` },
```

## Överväganden

1. **Typ av nyhet.** Typen Nyhet föreslås framför Pressmeddelande, då nyheten avser ett inlett arbete och inte ett fattat beslut.
2. **Lagens innehåll.** Nyheten återger endast lagens rubrik, nummer och utfärdandedag, vilka framgår av källan i bevakningsnotisen. Uppgifter om vilka verksamhetsutövare som omfattas, om vem som prövar frågan och om skyldigheternas närmare innehåll har inte kunnat bekräftas och har därför inte tagits med. Den tillhörande förordningen omnämns inte i nyheten.
3. **Förhållandet till instruktionen.** Nyheten hänvisar till 1, 4 och 12 §§ TJUVFS 2026:404. Den anger uttryckligen att myndigheten inte själv bedriver tillgreppsverksamhet, och den ger inget intryck av att myndigheten befattar sig med tillgripen egendom (5 §).
4. **Befintlig kanon.** Uppgifterna om cirka 40 anställda och om arbete på distans och i mörker överensstämmer med sidan Om myndigheten. Uppdraget anges, i likhet med övriga texter, som lämnat i den mån det har kunnat utrönas.
5. **Begränsningar.** Varje stycke innehåller högst en upplysning om myndighetens begränsningar, placerad sist i stycket. Ingressen och citatet innehåller ingen sådan upplysning.
6. **Blanketter.** Det enda förfarande som omnämns är ansökan om inbrottstillstånd, med hänvisning till blankett TMV 101. Någon ny blankett behövs inte, då bedömningen inte förutsätter någon handling från allmänheten.
7. **Tillgänglighet.** Nyheten innehåller inga tabeller eller sifferuppgifter som kräver fotnot. Vid genomförandet körs `node tools/teckensprak.mjs`.

## Uppgifter som inte har godkänts

1. Nyheten i sin helhet.
2. Uppgiften att myndigheten har inlett en bedömning.
3. Typen Nyhet och nyhetens datum.
4. Citatet från den tillförordnade generaltjuvdirektören.
5. Uppgiften att något datum för bedömningens avslutande inte har fastställts.

Bergström
Handläggare
