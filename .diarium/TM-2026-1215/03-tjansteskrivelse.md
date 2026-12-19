# TM 2026/1215-3 Tjänsteskrivelse

Dnr: TM 2026/1215-3
Datum: 2026-12-19
Ärendemening: Brister i webbplatsens återgivning på mobil enhet

## Utredning av orsaken

Sidorna med spaltindelning (klassen `cols` i `assets/style.css`) använder ett rutnät med spalterna `2fr 1fr`, och på smal skärm `1fr`. En sådan spalt kan inte bli smalare än sitt bredaste innehåll. På sidan Om myndigheten innehåller spalten tabeller som är bredare än skärmen, varvid hela spalten, och därmed brödtexten, har vidgats utanför skärmens högra kant. Sidhuvud, meny och driftmeddelande ligger utanför spaltindelningen och har därför inte berörts.

## Undersökning av övriga sidor

Samtliga sidor har undersökts i en skärmbredd om 390 bildpunkter, motsvarande en vanlig mobil enhet. Sidans totala bredd har uppmätts.

| Sida | Bredd före åtgärd | Bredd efter åtgärd |
| --- | --- | --- |
| Om myndigheten | 585 | 390 |
| Handläggningstider | 446 | 390 |
| Övriga sidor, inklusive blankettsidorna | 390 | 390 |

## Förslag

Spalterna anges med en lägsta bredd om noll (`minmax(0, 2fr) minmax(0, 1fr)`, och på smal skärm `minmax(0, 1fr)`). Brödtexten återges därmed inom skärmens bredd. Tabeller som är bredare än skärmen kan, som tidigare avsetts, förflyttas i sidled inom sin egen ruta, utan att brödtexten påverkas.

Åtgärden omfattar två rader i `assets/style.css`. Ingen text ändras, och `node tools/teckensprak.mjs` behöver inte köras.

## Uppgifter som inte har godkänts

1. Åtgärden i sin helhet.

Lundgren
Systemutvecklare
