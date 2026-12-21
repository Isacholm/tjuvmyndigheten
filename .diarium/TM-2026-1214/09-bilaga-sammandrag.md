# Sammandrag av webbplatsens fasta uppgifter

Bilaga till tjänsteskrivelse TM 2026/1214-2. Utkast; förs in i `.claude/styrdokument/` först vid genomförandet.

Sammandraget läses av samtliga befattningar i stället för webbplatsens sidor. Den som behöver en uppgift som inte finns här läser endast den berörda raden i källan. Webbredaktören uppdaterar sammandraget vid varje genomförande.

## Myndigheten (om-myndigheten.html)

- Cirka 40 anställda; samtliga arbetar på distans och i mörker.
- Tre avdelningar: Tillstånd, Deklaration samt Avdelningen för återlämnande (avvecklad 2019).
- Myndigheten söker 340 handläggare till Inbrottskön. Handläggningstid 14–22 månader.
- Från och med 2026 sker samtlig tilldelning av tillgreppsobjekt genom lottning.
- Andelen kvinnor bland registrerade yrkestjuvar: 23 procent.

## TJUVFS 2026:404 (myndighetsinstruktion.html)

Utfärdad 23 oktober 2026, träder i kraft 1 januari 2027.

- 1 § Förvaltningsmyndighet för frågor om tillgreppsverksamhet.
- 2 § Verka för rättssäkra, effektiva och konkurrensneutrala former.
- 3 § Särskilda uppgifter: tillstånd, yrkeslicenser, register, tilldelning och tillgreppskalender, deklarationer, tillsyn, bidrag och avgifter, statistik, konkurrens, vägledning.
- 4 § Bedriver inte själv tillgreppsverksamhet och medverkar inte vid enskilda tillgrepp.
- 5 § Befattar sig inte med tillgripen egendom.
- 6 § Ansvarar inte för återlämnande av tillgripen egendom.
- 7 § Omfattar inte tillgrepp av fortskaffningsmedel eller egenmäktigt förfarande.
- 8 § Prövar tillstånd och licenser.
- 9 § Tillsyn över villkor för tillstånd och licenser.
- 10 § Administrerar den årliga stöldgodsdeklarationen.
- 11 § Deklarerad egendom överlämnas inte till myndigheten.
- 12 § Handlingar ges in via e-tjänst eller död brevlåda.
- 13 § Samverkan med andra myndigheter.
- 14 § Beslut gäller endast inom verksamhetsområdet.
- 15 § Brottsutredning, beslag, frihetsberövande och påföljder ligger utanför ansvarsområdet.
- 16 § Myndigheten leds av en myndighetschef.
- 17 § Myndighetschefen är generaltjuvdirektör.
- 18 § Insynsråd med högst nio ledamöter.
- 19 § Tjuvombudsman.
- 20 § Visselblåsarfunktion.
- 21 § Avgifter för prövning, förnyelse, registrering m.m.
- 22 § Överklagande till Tjuvmyndighetens överklagandenämnd.
- 23 § Överklagandenämndens beslut överklagas till Tjuvmyndigheten.
- 24 § Verkställighetsföreskrifter.

## Blankettnummer (assets/site.js, TMV nnn, länk `tjanst.html?id=nnn`)

| Serie | Kategori | Använda nummer |
| --- | --- | --- |
| 1xx | Tillstånd | 101, 103–109 (även 202) |
| 3xx | Deklaration | 301–303, 306–308 (även 404, 505) |
| 4xx | Anmälan | 401–403, 405–409 |
| 6xx | Arbete | 601–603 |
| 7xx | Bestulen | 701–704 |
| 8xx–9xx | Övrigt | 801–806, 910 |

Ett nytt nummer kontrolleras med `grep -o "id: '[0-9]*'" assets/site.js`.

## Webbplatsens lägen

- Lättläst: texten återges i dubbel storlek och annat typsnitt; ingen särskild lättläst text skrivs.
- Lyssna: sidans innehåll återges i morsekod.
- Teckenspråk: varje ord byts mot sin transkription; efter textändring körs `node tools/teckensprak.mjs`.
