# Yttrande

Dnr: TM 2026/1217-6
Datum: 2026-12-21
Avser: Tjänsteskrivelse (TM 2026/1217-3)

## Iakttagelser

1. Placering. Posten förs in först i NEWS i `assets/site.js`, vilket är rätt ordning då NEWS är daterad i fallande följd. Ingen meny, SERVICES eller annan sida påverkas. Någon ny sida behövs inte.
2. Typ. Uppgiften `type: 'Nyhet'` bör utgå. Webbplatsen visar Nyhet som standard när typ saknas (`a.type || 'Nyhet'`), och övriga nyheter anger ingen typ. Endast Pressmeddelande anges uttryckligen.
3. Datum. Varje nyhet får sitt datum som ankare (`id="${a.date}"`). NEWS innehåller redan en post daterad 2026-12-21. Sammanfaller beslutsdatum med en befintlig post uppstår två element med samma ankare. Datum bör kontrolleras mot NEWS vid genomförandet.
4. Länkar. Länken `tjanst.html?id=101` leder till en befintlig blankett (TMV 101), och hänvisningen följer regel 14. Övriga hänvisningar i nyheten avser paragrafer i instruktionen. Dessa kan med fördel länkas till motsvarande ankare i `myndighetsinstruktion.html` (`#p4`, `#p12`), men det är inte ett villkor.
5. Korshänvisning. Uppgiften om cirka 40 anställda överensstämmer med `om-myndigheten.html`. Någon ändring av den sidan behövs inte.
6. Metadata och delningsbild berörs inte, då ingen ny sida tillkommer.

## Ställningstagande

Tillstyrker med ändringar.

Forsberg
Webbredaktör
