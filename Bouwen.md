In de bouwfase zet je jouw eerdere visiekaartje over naar Node.

Aanpak overzetten van jouw visitekaartje naar Node

1. Kopieer de CSS bestanden en alle afbeeldingen van jouw visitekaartje uit sprint 1 naar de /public map. Als je dat nodig vindt richt je mappen in onder /public, bijvoorbeeld /public/style voor je stylesheets en /public/images voor je afbeeldingen. Zoals in het college is uitgelegd zijn bestanden in de /public/ map bij het opstarten van jouw Node/Express omgeving bereikbaar op http://localhost:8000. Als je straks vanuit jouw HTML verwijst dan doe je dat dus naar /style/style.css als je CSS bestand in het mapje /public/style/style.css staat.

2. Je gaat jouw HTML broncode uit elkaar halen en in drie delen opsplitsen: De hele sectie, inclusief de openen tag komen in /views/partials/head.ejs te staan. De en tags komen in /views/partials/foot.ejs te staan. Deze delen zetten we apart neer omdat ze op elke pagina in een site hetzelfde zijn. Met Embedded JavaScript (EJS) kunnen we deze delen includen en hoeven we onszelf minder te herhalen.. DRY FTW!

3. Zet de rest van de HTML van jouw visitekaartje in /views/index.ejs. Let op: overschrijf bij het kopiëren de eerste en laatste regel niet! De opdracht die je hier ziet is de EJS manier om bestanden te includen: <%- include('./partials/head') %> zegt zoveel als, neem de inhoud van het head.ejs bestand en plaats dat hier.

4. Ga na of er eventueel extra code is die je als include wilt opnemen omdat het op meerdere pagina’s herhaald wordt, bijvoorbeeld een menu. Maak een extra bestand aan aan voor je menu /views/partials/menu.ejs en include het op dezelfde manier als bij (3).


### Materiaal
* [Client-Server Overview](https://developer.mozilla.org/en-US/docs/Learn/Server-side/First_steps/Client-Server_overview), voor als je het verhaal over client-server systemen nog eens rustig wilt nalezen op MDN.

* [Introduction to the server side](https://developer.mozilla.org/en-US/docs/Learn/Server-side/First_steps/Introduction), voor als je het verhaal over server side programming nog eens rustig wilt nalezen op MDN.

* [Express/node introduction](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction), voor als je het verhaal over Node en Express nog eens rustig wilt nalezen op MDN.