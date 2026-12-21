# Yttrande

Dnr: TM 2026/1214-6
Datum: 2026-12-21
Avser: Tjänsteskrivelse (TM 2026/1214-2)

## Iakttagelser

Sammandragets avsnitt Webbplatsens lägen har kontrollerats mot `assets/site.js`, `assets/style.css`, nyhetsmeddelandet om tillgängligheten och `tools/teckensprak.mjs`.

1. Lättläst. Uppgiften att texten återges i dubbel storlek och annat typsnitt stämmer. Uppgiften att "ingen särskild lättläst text skrivs" är otillräcklig. Webbplatsen använder särskilda textdelar för lägena (`lattlast-only`, `not-lattlast` och `morse-only`), bland annat i blanketternas del J och i bilagorna. Dessa nämns i tillgänglighetssamordnarens befattningsbeskrivning. Enligt åtgärd 2 läser tillgänglighetssamordnaren endast tjänsteskrivelsen, Myndighetens skrivregler och sammandraget. Sammandraget bör därför ange att sådana textdelar finns och när de används.

2. Lyssna. Uppgiften att sidans innehåll återges i morsekod stämmer. Sammandraget bör kompletteras med att läget även avgör utskrift av blanketter och bilagor (klassen `morse-print`) och att blanketter och bilagor i hörbart format inte kan spelas upp. Utan dessa uppgifter kan tillgänglighetssamordnaren inte bedöma ett förslag som rör blanketter.

3. Teckenspråk. Uppgiften att varje ord byts mot sin transkription stämmer. Webbplatsen anger även att ord som saknar etablerat tecken bokstaveras, att transkriptionen görs automatiskt ord för ord och att videor med teckenspråkstolk inte tillhandahålls. Förbehållet bör föras in, eftersom det ingår i myndighetens offentliggjorda uppgifter om läget och inte bör motsägas av ett förslag.

4. Körning av `node tools/teckensprak.mjs`. Uppgiften att skriptet körs efter textändring stämmer, eftersom skriptet bygger om ordlistan från webbplatsens texter. Skriptet kontrollerar däremot inte att nya ord täcks av ordlistan. Sammandraget bör inte ge intryck av att körningen i sig är en kontroll. Kontrollen av täckning kvarstår som arbetsuppgift för tillgänglighetssamordnaren.

5. Tjänsteskrivelsen anger att förslaget inte innebär några ändringar på webbplatsen. Uppgiften är förenlig med regel 17 och 18 i Myndighetens skrivregler, eftersom ingen ny text publiceras. Körning av `node tools/teckensprak.mjs` är därför inte aktuell i ärendet. Vid genomförandet förs ingen text in på webbplatsen och någon förnyad tillgänglighetsgranskning av webbplatsen behövs inte, under förutsättning att sammandraget förs in endast under `.claude/styrdokument/`.

6. Tillgänglighetssamordnarens övriga underlag, såsom kontroll mot WCAG 2.1 AA, omfattas inte av sammandraget. Åtgärd 2 påverkar inte den kontrollen så länge tillgänglighetssamordnaren får läsa berörd webbsida eller berörda rader i källan. Detta bör anges uttryckligen i åtgärd 2.

## Ställningstagande

Tillstyrker med ändringar. Ändringarna avser iakttagelserna 1–4 och 6.

Sjöberg
Tillgänglighetssamordnare
