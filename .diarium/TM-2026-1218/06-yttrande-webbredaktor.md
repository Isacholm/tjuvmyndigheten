# Yttrande

Dnr: TM 2026/1218-6
Datum: 2026-12-21
Avser: Tjänsteskrivelse (TM 2026/1218-3)

## Iakttagelser

1. Placering. Posten förs in i `SERVICES` i `assets/site.js` efter TMV 807 och före TMV 910, vilket följer nuvarande ordning (801–807, därefter 910). Kategorin `ovrigt` visas som Övriga e-tjänster. Numret 808 är ledigt, och ingen annan post använder det.
2. Fältformat. Del G läggs in som `808: [...]` i `BLANKETT_RUTOR`, efter posten 807, med samma form som övriga poster: etikett, typ (`short`, `text` eller `check`) och eventuell hjälptext eller alternativ. De föreslagna fälten följer formatet. Typen `text` ger högt, brett fält, vilket passar fält 1.
3. Länkar. Löptexten omnämner stöldgodsdeklaration utan länk. Hänvisningen bör lämnas som "blankett TMV 301" med länk till `tjanst.html?id=301` (regel 14). Länken `tjanst.html?id=808` till den nya blanketten uppstår av sig själv när posten har lagts in.
4. Korshänvisning. Sidan för TMV 301 bör vid genomförandet kompletteras med en upplysning om att deklarationen kan begäras utlämnad på blankett TMV 808. Detta är en rekommendation. Ändringen kräver beslut.
5. Löptext. Löptexten består av fyra stycken som ska återges som fyra `<p>` i `extra`. Texten återger inte en rubrik. Bilagan TMV 910 berörs inte, och uppgiften att ingen e-tjänst inrättas stämmer med att blanketten skrivs ut från e-tjänstens sida.
6. Metadata och delningsbild berörs inte, då ingen ny sida tillkommer.

## Ställningstagande

Tillstyrker med ändringar.

Forsberg
Webbredaktör
