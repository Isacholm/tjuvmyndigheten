# Tjänsteskrivelse

Dnr: TM 2026/1214-2
Datum: 2026-12-21
Ärende: Uppdrag att halvera myndighetens kostnader för beredning
Handläggare: Bergström, handläggare

## Bakgrund

Den tillförordnade generaltjuvdirektören har den 16 december 2026 gett myndigheten i uppdrag att halvera kostnaderna för beredning (aktbilaga 1). Kostnaderna mäts i förbrukade beräkningsenheter. Utgångsvärdet är cirka 400 000–700 000 enheter per ärende och cirka 1,5–2,5 miljoner enheter per ordinarie körning. Målet är högst 350 000 enheter per ärende och högst 1,25 miljoner enheter per ordinarie körning.

Den största förbrukningen uppstår, i den mån det har kunnat utrönas, när varje befattning läser webbplatsens sidor och ärendets akt i sin helhet, när samtliga befattningar använder den starkaste beräkningsmodellen och när yttranden blir omfattande. Förslaget riktas mot dessa tre förhållanden. Besparingarna nedan är uppskattningar och har inte kunnat beräknas mot uppmätta värden per befattning.

## Förslag

### Åtgärd 1. Gemensamt sammandrag av webbplatsens fasta uppgifter

Ett sammandrag förs in som `.claude/styrdokument/sammandrag.md`, om högst cirka 4 KB. Samtliga befattningar läser sammandraget i stället för webbplatsens sidor. Den som behöver en uppgift som inte finns i sammandraget läser endast de berörda raderna i källan, inte sidan i sin helhet.

Sammandraget innehåller

- antal anställda,
- avdelningar,
- Inbrottskön och dess handläggningstid,
- att tilldelning sker genom lottning,
- paragraferna i TJUVFS 2026:404, en rad per paragraf,
- blankettnummerserierna och använda nummer,
- webbplatsens lägen Lättläst, Lyssna och Teckenspråk.

Webbredaktören uppdaterar sammandraget vid varje genomförande där en uppgift i sammandraget ändras. Webbredaktörens befattningsbeskrivning kompletteras med denna uppgift, och samtliga befattningsbeskrivningars underlag ändras från webbplatsens sidor till sammandraget. Ett utkast till sammandrag bifogas (bilaga).

Förväntad besparing: cirka 100 000–200 000 enheter per ärende, motsvarande 25–30 procent av utgångsvärdet.

Mätning: internrevisorn jämför antal lästa enheter per befattning och ärende före och efter genomförandet, och kontrollerar i ett urval om någon befattning har läst en webbplatssida i sin helhet. Sammandragets storlek kontrolleras med `wc -c`.

### Åtgärd 2. Begränsad läsning av akten

Juristen, språkgranskaren, webbredaktören och tillgänglighetssamordnaren läser endast tjänsteskrivelsen, eller den senaste reviderade tjänsteskrivelsen, samt Myndighetens skrivregler och sammandraget. Endast kvalitetssamordnaren och kommunikatören (ledningssekreteraren) läser hela akten. Befattningsbeskrivningarna ändras i enlighet härmed.

Förväntad besparing: cirka 50 000–100 000 enheter per ärende, och mer i ärenden med återremiss.

Mätning: internrevisorn redovisar förbrukningen i granskningssteget per ärende och kontrollerar i ett urval att granskarna inte har läst andra handlingar i akten än tjänsteskrivelsen.

### Åtgärd 3. Beräkningsmodell per befattning

I varje befattningsbeskrivnings frontmatter införs fältet `model:` enligt följande.

| Beräkningsmodell | Befattningar |
| --- | --- |
| `haiku` | registrator, omvärldsbevakare, mediebevakare |
| `sonnet` | språkgranskare, webbredaktör, tillgänglighetssamordnare, statistiker, kommunikatör, ledningssekreterare |
| starkaste modellen (`opus`) | jurist, handläggare, systemutvecklare, kvalitetssamordnare, internrevisor |

Befattningar med rutinmässiga uppgifter tilldelas därmed lättare beräkningsmodeller. Befattningar som prövar förslag i sak, upprättar förslag eller granskar myndighetens arbete behåller den starkaste beräkningsmodellen. Ledningssekreterare finns inte som befattning i 2 § arbetsordningen; fältet införs för den befattningen när en befattningsbeskrivning har upprättats.

Förväntad besparing: förbrukningen i enheter påverkas begränsat, men kostnaden per enhet för de nio befattningar som byter modell minskar väsentligt. Den sammanlagda kostnadsminskningen uppskattas till 15–25 procent av utgångsvärdet.

Mätning: internrevisorn redovisar förbrukningen per befattning och beräkningsmodell, och kontrollerar att fältet `model:` finns i samtliga befattningsbeskrivningar.

### Åtgärd 4. Övre gräns för yttranden

Ett yttrande får innehålla högst 15 iakttagelser. Ett yttrande utan erinran får vara högst tio rader. Gränsen förs in i granskarnas befattningsbeskrivningar.

Förväntad besparing: cirka 20 000–50 000 enheter per ärende, samt färre återremisser som grundas på iakttagelser av mindre vikt.

Mätning: internrevisorn räknar antalet iakttagelser och rader i samtliga yttranden under perioden och redovisar avvikelser.

### Åtgärd 5. Internrevisorns uppföljning

I varje revisionsrapport redovisar internrevisorn förbrukningen i beräkningsenheter per ärende och per ordinarie körning, jämfört med målet om högst 350 000 enheter per ärende och 1,25 miljoner enheter per körning. Ärenden och körningar som överskrider målet anges särskilt, med angivande av vilken befattning som svarar för den största förbrukningen.

Förväntad besparing: ingen direkt besparing. Åtgärden är en förutsättning för att utfallet av åtgärderna 1–4 ska kunna följas upp.

Mätning: uppföljningen redovisas i varje revisionsrapport från och med den första ordinarie körningen efter genomförandet.

## Sammanlagd effekt

Åtgärderna 1–4 bedöms tillsammans minska kostnaden per ärende med 50–60 procent i förhållande till utgångsvärdet, vilket motsvarar målet. Utfallet kan inte fastställas förrän internrevisorn har följt upp minst en ordinarie körning efter genomförandet.

## Genomförande

Efter besked införs sammandraget, fältet `model:` och ändringarna i befattningsbeskrivningarna i ärendets gren. Sammandraget och ändringarna i befattningsbeskrivningarna förs inte in före besked. Åtgärderna 2 och 4 innebär ändringar i befattningsbeskrivningar som omfattas av 13 § arbetsordningen; de bereds här samlat inom ramen för uppdraget. Internrevisorns egen befattningsbeskrivning ändras endast genom fältet `model:` och uppföljningsuppgiften i åtgärd 5, vilka har angetts av den tillförordnade generaltjuvdirektören.

Förslaget innebär inga ändringar på webbplatsen, inga nya blanketter och ingen nyhet.

## Uppgifter som inte har godkänts

- Sammandragets innehåll och omfattning om högst cirka 4 KB.
- Fördelningen av beräkningsmodeller per befattning.
- Att kommunikatören läser hela akten i egenskap av ledningssekreterare, då befattningen ledningssekreterare saknas i 2 § arbetsordningen.
- Gränsen om 15 iakttagelser per yttrande och tio rader för yttrande utan erinran.
- De uppskattade besparingarna per åtgärd.

## Bilaga

Utkast till `.claude/styrdokument/sammandrag.md` (cirka 3,2 KB) har upprättats och förs in vid genomförandet.

Bergström
Handläggare
