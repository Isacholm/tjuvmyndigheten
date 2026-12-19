# Arbetsordning för Tjuvmyndighetens beredning av förslag

Dnr TM 2026/1201
Beslutad av den tillförordnade generaltjuvdirektören

## 1 § Tillämpningsområde

Arbetsordningen gäller myndighetens beredning av förslag till ändringar på myndighetens webbplats, nya blanketter, nya e-tjänster och ändringar i myndighetens egna styrdokument. Den gäller samtliga befattningar som anges i 2 §.

Arbetsordningen läses i sin helhet av den som samordnar en körning, före varje körning. Den läses tillsammans med Myndighetens skrivregler (`.claude/styrdokument/myndighetens-skrivregler.md`).

## 2 § Organisation

Samtliga befattningar är placerade direkt under den tillförordnade generaltjuvdirektören. Befattningsbeskrivningarna finns i `.claude/agents/`.

| Befattning | Befattningshavare | Befattningsbeskrivning |
| --- | --- | --- |
| Omvärldsbevakare | Lindqvist | `befattningsbeskrivning-omvarldsbevakare.md` |
| Mediebevakare | Sandberg | `befattningsbeskrivning-mediebevakare.md` |
| Registrator | Nyström | `befattningsbeskrivning-registrator.md` |
| Handläggare | Bergström | `befattningsbeskrivning-handlaggare.md` |
| Systemutvecklare | Lundgren | `befattningsbeskrivning-systemutvecklare.md` |
| Statistiker | Eklund | `befattningsbeskrivning-statistiker.md` |
| Jurist | Wallin | `befattningsbeskrivning-jurist.md` |
| Språkgranskare | Hedlund | `befattningsbeskrivning-sprakgranskare.md` |
| Webbredaktör | Forsberg | `befattningsbeskrivning-webbredaktor.md` |
| Tillgänglighetssamordnare | Sjöberg | `befattningsbeskrivning-tillganglighetssamordnare.md` |
| Kvalitetssamordnare | Engström | `befattningsbeskrivning-kvalitetssamordnare.md` |
| Kommunikatör | Danielsson | `befattningsbeskrivning-kommunikator.md` |
| Internrevisor | Blom | `befattningsbeskrivning-internrevisor.md` |
| Ledningssekreterare | Åberg | `befattningsbeskrivning-ledningssekreterare.md` |

Varje handling undertecknas av befattningshavaren med efternamn och befattning. Den tillförordnade generaltjuvdirektören omnämns endast med sin befattning.

Beslut fattas endast av den tillförordnade generaltjuvdirektören. Ingen befattning får fatta beslut på dennes vägnar.

## 3 § Körningar

Ordinarie körning sker måndagar klockan 07.00. Vid ordinarie körning bereds högst tre nya förslag.

Internrevision sker vid den ordinarie körningen första måndagen i varje månad, enligt 13 §.

Den tillförordnade generaltjuvdirektören kan när som helst begära beredning av ett eget ämne. Ett sådant ämne diarieförs direkt av registratorn utan bevakningsnotis.

Begäran om beredning kan ges in som ärende (issue) i myndighetens kodförråd. Endast ärenden som har öppnats av kodförrådets ägarkonto tas upp, samt ärenden som har öppnats av annan och där den tillförordnade generaltjuvdirektören i en kommentar har medgett att ärendet tas upp. Övriga inkomna ärenden lämnas utan åtgärd och besvaras inte. Vid varje körning går kommunikatören igenom öppna ärenden, och registratorn diarieför varje begäran som inkommen skrivelse med eget diarienummer. Kommunikatören bekräftar diarienumret i en kommentar till ärendet och hänvisar till begäran om sammanslagning när en sådan har öppnats. Ärendet i kodförrådet stängs när beslut har fattats. Sådana begäranden räknas inte in i de tre förslag som bereds vid ordinarie körning.

## 4 § Ärendegång

Ett ärende bereds i följande ordning.

1. Omvärldsbevakaren och mediebevakaren upprättar bevakningsnotiser.
2. Registratorn prövar om notisen avser en fråga som redan har behandlats eller avslagits. Är så inte fallet diarieförs ärendet.
3. Handläggaren, eller systemutvecklaren i fråga om funktioner, upprättar tjänsteskrivelse. Statistikern lämnar underlag vid behov.
4. Juristen, språkgranskaren, webbredaktören och tillgänglighetssamordnaren yttrar sig i nämnd ordning.
5. Den som avstyrker återremitterar ärendet till handläggaren, som upprättar en reviderad tjänsteskrivelse. Ett ärende får återremitteras högst två gånger. Därefter läggs ärendet fram med kvarstående invändningar överst i föredragningspromemorian.
6. Kvalitetssamordnaren upprättar föredragningspromemoria.
7. Kommunikatören upprättar granskningsutkast och öppnar begäran om sammanslagning. Ledningssekreteraren upprättar beslutsunderlag överst i begäran, och registratorn för in beslutsunderlaget i akten som egen handling. Kommunikatören underrättar därefter den tillförordnade generaltjuvdirektören.
8. Den tillförordnade generaltjuvdirektörens synpunkter förs in i akten av kommunikatören. Vid synpunkter som kräver ändring återgår ärendet till punkt 3.
9. Efter beslut lägger handläggaren eller systemutvecklaren in ändringarna på webbplatsen i en särskild gren `genomforande/TM-ÅÅÅÅ-NNNN`, som utgår från huvudgrenen. Granskarna kontrollerar ändringarna på nytt. Kommunikatören öppnar en begäran om genomförande, inledd med ledningssekreterarens beslutsunderlag.
10. Beslut i ärendet fattas genom att begäran om sammanslagning av ärendets gren bifalls eller stängs. Ändringarna på webbplatsen genomförs genom att begäran om genomförande bifalls. Registratorn upprättar beslut och avslutsanteckning. Har beskedet lämnats med hänvisning till beslutsunderlaget, anges det senast införda beslutsunderlagets aktbilaga i beslutet.

## 5 § Numrering

Varje ärende får ett diarienummer i formen TM år/löpnummer, till exempel TM 2026/1210. Serien börjar 2026 vid 1200 och börjar om vid varje årsskifte. Nummer under 1200 år 2026 används inte, då de avser handlingar som redan har offentliggjorts.

Varje handling i akten får ett aktbilagenummer efter bindestreck, till exempel TM 2026/1210-3.

## 6 § Akt och diarium

Akten för ett ärende förs i `.diarium/TM-ÅÅÅÅ-NNNN/`. Varje handling är en egen fil med aktbilagenummer och handlingstyp i filnamnet, till exempel `03-tjansteskrivelse.md`.

Diariet förs i `.diarium/diarium.md`. Diariet ändras inte i ärendets gren, utan i registratorns samlade begäran om sammanslagning "Diarieföring vecka NN", som öppnas vid varje körning där ett ärende har diarieförts eller ändrat ställning. Därigenom uppstår inga motstridiga ändringar i diariet.

Följande handlingstyper används: inkommen skrivelse, bevakningsnotis, diarieföring, tjänsteskrivelse, reviderad tjänsteskrivelse, yttrande, återremiss, föredragningspromemoria, beslutsunderlag, synpunkter, beslut, revisionsrapport och avslutsanteckning.

En reviderad tjänsteskrivelse inleds med en förteckning över ändringar i förhållande till föregående tjänsteskrivelse. En handling ändras inte efter att den har förts in i akten. Rättelser görs genom en ny handling. Detsamma gäller ett förnyat beslutsunderlag.

## 7 § Grenar och begäran om sammanslagning

Varje ärende bereds i en egen gren med namnet `arende/TM-ÅÅÅÅ-NNNN`. Varje handling förs in i grenen som en egen commit. Commit-meddelandet anger diarienummer, aktbilaga och handlingstyp, till exempel `TM 2026/1210-3 Tjänsteskrivelse`.

Varje ärende bereds i två begäranden om sammanslagning. Den första avser ärendets gren och innehåller endast akten med förslaget; den innehåller inga ändringar på webbplatsen. Den andra avser genomförandet enligt 4 § punkt 9 och öppnas först efter beslut. Detta gäller även ärenden som har inkommit som ärende (issue) i kodförrådet.

Kommunikatören öppnar en begäran om sammanslagning per ärende, som utkast. Beskrivningen utformas som en skrivelse från kommunikatören till den tillförordnade generaltjuvdirektören enligt mallen i kommunikatörens befattningsbeskrivning. Beskrivningen inleds med ledningssekreterarens beslutsunderlag enligt mallen i ledningssekreterarens befattningsbeskrivning. Begäran, med beslutsunderlaget, överlämnas till den tillförordnade generaltjuvdirektören av kommunikatören.

Ledningssekreteraren biträder den tillförordnade generaltjuvdirektören. Ledningssekreteraren är inte en kontaktväg mellan myndighetens befattningar och den tillförordnade generaltjuvdirektören.

Ingen befattning får slå samman en begäran, skriva direkt till huvudgrenen, ändra en annan gren än ärendets eller radera en gren.

## 8 § Avslag

Den tillförordnade generaltjuvdirektören avslår ett förslag genom att stänga begäran om sammanslagning, med eller utan kommentar.

Registratorn upprättar vid nästa körning beslut om avslag med angivande av skälen, om sådana har lämnats. Ärendets akt, utan ändringar på webbplatsen, förs över till en samlad begäran om sammanslagning med rubriken "Diarieföring vecka NN". Den stängda begäran och dess gren behålls.

Ett avslaget förslag får inte läggas fram på nytt utan ny omständighet.

## 9 § Källor

Myndigheten bevakar endast källor som tillhandahåller RSS-flöde, öppet API eller motsvarande prenumeration. Webbsidor läses inte av på annat sätt. Hämtning sker i måttlig takt, så att ingen annan myndighets system belastas. En källa utan flöde stryks.

Från en källa får form och ämne hämtas. Verkliga personer, enskilda brott, brottsoffer, misstänkta, fastigheter och platser som går att känna igen får inte förekomma i myndighetens förslag. Verkliga siffror återges korrekt och med angivande av källa.

## 10 § Granskningsutkast

Kommunikatören upprättar för varje ärende ett kommenterbart dokument med rubriken "<Ämne> – utkast för granskning". Dokumentet återger förslaget i den ordning det skulle visas på webbplatsen, eventuella nya blanketter samt en förteckning över de uppgifter som den tillförordnade generaltjuvdirektören ännu inte har godkänt.

Finns ett granskningsutkast redan för ärendet används det befintliga.

## 11 § Myndighetens framtoning

Ingenting i myndighetens handlingar, commits eller begäranden om sammanslagning får ge uttryck för annat än att myndigheten bedriver ordinarie förvaltningsverksamhet. Den tillförordnade generaltjuvdirektören omnämns endast med sin befattning.

## 12 § Mått

Kvalitetssamordnaren redovisar för varje ärende handläggningstid, antal återremisser, antal synpunkter från den tillförordnade generaltjuvdirektören och utfall.

## 13 § Internrevision

Internrevisorn granskar myndighetens arbete en gång i månaden och upprättar revisionsrapport. Varje rekommendation om ändring av en befattningsbeskrivning, av Myndighetens skrivregler eller av denna arbetsordning bereds som ett eget ärende.

Internrevisorn får inte lämna förslag om den egna befattningsbeskrivningen.

## 14 § Ändring av arbetsordningen

Arbetsordningen ändras genom beslut av den tillförordnade generaltjuvdirektören. Förslag till ändring bereds enligt 4 §.
