#Iteration 5 v. 17 **Construction**
|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|Krav|
|----|-------|------|----------:|----------:|---:|
|Design|Inloggningssida|Klart|4 h|2 h|[3.1](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Design|Laddningscen + wrapper|Påbörjat|Oplanerat|1 h|[3.1](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Implementera|Klient och server kommunicerar|Klart|2 h|2 h|[1.2](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Implementera|Spara data om användare|Klart|8 h|7 h|[1.4](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Studera, ladda ned|MongoDB|Klart|Oplanerat|1 h|[1.4](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Implementera|Göra API anrop till Instagram|Ej påbörjat|3 h| h|[1.2](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Dokumentation|Arkitekturdokument|Påbörjat|1 h|1 h||
|Dokumentation|Testdokument|Påbörjat|2 h|3 h||
|Dokumentation|Skissa på prototyp|Klart|1 h|1 h||
|**Sammanlagt**|||**20 h**|**19 h**|

####Mål
* Startsidans design är färdigställd
* Klienten kan snacka med servern
* Data om en ny användaren sparas i mongoDB
* Servern kan göra anrop till instagrams API
* Göra tester och dokumentera dem

####Avvikelser
Jag sprang på flera små problem som gjorde att implementera kommunication mellan server och klient tog längre tid. Jag har också ett problem med att spra användaren profil en gång och fick prova runt med flera olika lösningar innan jag hittade en som passade.

Jag är lite orolig att jag inte kommer lösa att servern hämtar ny statistik en gång i veckan. Men har lägt till detta på risklistan.

Uppstod några småproblem med promises.

Fortfarande inte fixat problemet som uppstår när man loggar ut, tror jag har en lösning till det dock!


#Iteration 6 v. 18 **Construction**
|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|Krav|
|----|-------|------|----------:|----------:|---:|
|Dokumentation|Färdigställa arkitekturdokument|Klart|0.5 h|0.5 h||
|Dokumentation|Uppdatera risklistan|Klart|1 h|0.5 h||
|Dokumentation|Uppdatera kravspec.|Klart|0.5 h|0.5 h||
|Implementera|Hämta sparad användare|Klart|4 h|2 h|[1.5](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Implementera|Göra API anrop till Instagram|Påbörjat|3 h|4 h|[1.2](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Implementera|Spara ny hämtad statistik i array|Påbörjat|7 h|6 h|[1.4](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Implementera|Fixa mongoDB + auth0|Klart|Oplanerat|3 h||
|Implementera|Logga ut|Klart|2 h|0.5 h|[1.1](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Implementera|Kommentera kod|Ej påbörjat|2 h| h||
|**Sammanlagt**|||**20 h**|**17 h**|

####Mål 
Milstolpen som jag måste komma förbi denna veckan är att kunna hämta och spara information(+statistik) om användaren till databasen. På så sätt är det stora arbetet med applikationen igång och kan avslutas veckan där på.

####Avvikelser
När jag skulle börja hämta en användare från databasen hade jag sparat användaren varje gång den loggat in, detta gjorde att det fanns några dubbletter i db. Därför valde jag att radera db och börja om, men då uppstod ett problem som gjorde att jag inte kunde öppna db längre. Jag fick söka runt efter några svar och hittade ganska snabbt en lösning. 

När jag sedan skulle skicka över access_token till server-sidan började det större problemet. Jag var tvungen att ändra en hel del i min kod och tillslut fungerade inte längre Auth0. Efter jag skrivit om mycket utav koden fick jag det att fungera igen, och bättre än innan till och med! 

Tydligen så ger Auth0 mig ett annat access_token än det jag behöver för att göra api-förfrågningar mot instagram. kanske måste byta från Auth0 och göra min egen autentisering? Hittade lösningen efter jag kollat runt två timmar, visade sig att jag letade för tidigt i koden.


#Iteration 7 v. 19 **Construction**
|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|Krav|
|----|-------|------|----------:|----------:|---:|
|Dokumentation|Uppdatera risklistan|Klart|1 h|0.5 h||
|Dokumentation|Uppdatera kravspec.|Klart|0.5 h|0.5 h||
|Dokumentation|Skisser|Klart|0.5 h|0.5 h||
|Dokumentation|Testdokumentation|Klart|2 h|2 h||
|Implementera|Räkna ut statistik|Påbörjat|7 h|2 h|[1.2](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Implementera|Skapa räknande array med Media, följare och de användarens följer|Klart|↑|2 h||
|Implementera|Topp tio utav användarens populäraste bilder|Klart|4 h|5.5 h|[1.3](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Design|Topp tio utav användarens populäraste bilder|Påbörjat|4 h|2 h|[1.3](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Implementera|Servern uppdaterar sparad statistik en gång i veckan|Ej påbörjat|5 h| h|[4.1](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Implementera|Cacha data på servern|Klart |5 h|4 h|[5.1](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Implementera|Hämta redan existerande användare (igen), uppdatera och spara ny användare|Klart|Oplanerat|3 h|[1.4](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Implementera|Slideshow|Påbörjat|4 h|4 h||
|**Sammanlagt**|||**28 h**|**25 h**|

####Mål
Under de två förra construction veckorna var jag nere och hälsade på min familj i skåne då jag skulle iväg och tävla med hästen. Detta medförde att jag inte la lika mycket tid som jag hade behövt under de två veckorna. Detta skall tasd igen under denna sista construction veckan.
Målet denna vecka är att få klart det stora delar utav applikationen. I slutet utav veckan ska applikationen vara klar med några mindre buggar, så veckan därefter kan finslipningen påbörjas. På så sätt så finns det en fungerade applikation som något skulle hända och en stor försening skulle ske.

####Avvikelser
När en användare loggar in skall servern kolla om den redan finns i db redan. Dock så uppstod ett problem och mongoose `find()` function retunerar inget längre. Det är konstigt då din gjorde det innan. Men det visade sig att min commandotaolk där jag hade öppnat mongoDB hade hängt sig. Suck. 

Min "Top tio"-funktion går inte att genomföra på det viset som jag hade tänkt. Jag ville ha top tio utav användarens ALLA bilder. dock ger instagrams API en bara tillgång tio de 20 senaste bilderna. Detta gör att min funktion bara ger top tio utav de senaste 20 bilderna. Jag kanske ska göra om det till top tre istället eftersom detta problemet uppstod. Men jag väntar lite innan jag gör det och ser om jag kanske hittar någon annan lösning.

Det tog längre tid med chachningen på serven då jag valde att omstrukturera min kod på server-sidan och då uppstod några problem som tog lite längre tid att lösa eftersom det var så sent på dagen.