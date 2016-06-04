#Iteration 5 v. 20 **Transistion**
|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|Krav|
|----|-------|------|----------:|----------:|---:|
|Publikation|Publicera applikationen live|Klart|4 h|6 h||
|Design|Skapa slideshow|Ej påbörjat|5 h|Avbrutet||
|Implementation|Skapa scroll|Påbörjat|Oplanerat|6 h|[3.4](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation-ny-id%C3%A9)|
|Implementation|Knapp för att skolla ned|Påbörjat|Oplanerat|3 h||
|Implementation|Grafer för att presentera media, followed_by och follows|Klart|5 h|6h|[3.2, 3.3](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation-ny-id%C3%A9)|
|Implementation|Profil-ruta|Klart|Oplanerat|2 h|[3.9](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation-ny-id%C3%A9)|
|Implementation|Ta bort onödigt access_token|Klart|1 h|1 h||
|Implementation|Dynamiskt räkna ut hur många slides|Klart|3 h|1.5 h||
|Implementation|En gång i veckan uppdatera statistiken|Påbörjat|5 h| Flyttas till nästa vecka|[4.1](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation-ny-id%C3%A9)|
|**Sammanlagt**|||**23h**|**25.5h**||

#####Kvar att göra - uppdaterades 23/5:
* Applikationen ger feedback vid server- och api-fel
* Uppdatera dokument: arkitektur och installationsaanvisningar
* Live versionen fungerar - check
* Olika färger på graferna - check
* Laddningsscener
* Profilen släpper vid scoll up
* Favicon
* Tryck på pil-ned tar en till nästa data 

Extra om så hinner:
* Responsiv
* Navigation mellan informationen

#####Avvikelser
efter mitt användartest 1.2 med Sara om Slides vs. Scroll bestämde jag mig för att byta ut slidesen mot en scroll istället. På detta sättet kanske jag kommer undan mitt problem med att graferna inte syns i de aktiva slidesn.

Profil-rutan skall stanna när man börjar skrolla, men jag har problem att få ner den där den var från början när jag scrollat upp igen.

Det uppstod några lösenords-inblandade problem när jag försökte ansluta till min digitaloscean-droplet med SSH. När jag sedan kom in i min maskin med ssh hade jag stora problem med att starta en mongoDB och skapa en connection till den. Det visade sig att jag tyvärr inte kunde starta en mongoDb på någon annan port än deras default 27017. Och eftersom jag trodde att min port till mitt ip-nummer skulle vara den samma så gav det bara felmeddelandet ´connection refused´. Och när jag googlade på det felmeddelandet var nästan alla svar det samma - jag hade för lite minne kvar. Vilket var jättekonstigt då jag bara använt 10%. När jag sedan provade runt själv testade jag att ändå min port till 8080 och mongos port var fortfarande 27017 och då fungerade det.

Fick inte knappen att scrolla ner med att fungera. Det triggade bara igång scrollen och det ledde till en dubbel scroll. Valde istället att ha den som en "knapp" som visar att man ska scrolla ner och när användaren är längst ner ändras knappen till en pil uppåt som man kan klicka på. Kanske får tid över att fixa detta och/eller förtydliga med popuprutor.

#Iteration 6 v. 21 och 22 **Avslut**
|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|Krav|
|----|-------|------|----------:|----------:|---:|
|Dokumentation|Installationsanvisningar|Klart|2 h|0.5 h||
|Dokumentation|Uppdatera teknisk specifikation|Klart|1 h|0.5 h||
|Dokumentation|Tester|Klart|1 h|2.5 h||
|Implementation|Kommentera kod|Klart|1 h|2 h||
|Implementation|En gång om dagen uppdatera statistiken|Klart|5 h|5 h|[4.1](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation-ny-id%C3%A9)|
|Implementation|Informations ruta|Klart|2 h|2 h||
|Implementation|Knapp med pil ned tar användaren till nästa data|Klart|Oplanerat|3 h||
|Design|Förbättra laddningsscener|Klart|1 h|1 h|[3.6](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation-ny-id%C3%A9)|
|Design|Favicon|Klart|1 h|0.5 h||
|Design|Statistiksida|Klart|1 h|1 h||
|Design|Titlar till data|Klart|1 h|1 h||
|Test|Skapa test användare till examinationen|Klart|1 h|1 h||
|Test|Fixa testdata, ta bort onödig data|Klart|Oplanerat|1.5 h||
|Presentation|Skapa presentation|Klart|3 h|4 h||
|Presentation|Träna på presentationen|Klart|Oplanerat|3.5 h||
|Presentation|Presentera presentationen|Klart|1 h|1 h||
|**Sammanlagt**|||**22h**|**30h**||

#####Avvikelser
Trodde jag var klar med att spara data en gång om dagen men såg sedan att uppdateringen inte sparades och detta tog lite tid att hitta. Men problemet gick snabbt att lösa. När jag sedan hade löst detta hade ny data sparats till databasen och när jag försökte ta bort detta ändrades alla använder till en använde, så jag valde att radera hela databasen och lägga in lite test-data istället! Detta gjorde att jag var tvungen att lite extra tid på detta vilket inte var planerat.

Av någon okänd anledning uppdaterade den publika applikationen statistiken var andra minut. Detta gjorde att det blev för mycket data i databasen och statistiken för alla användare förstördes. Problemet är var att den publika serven inte var uppdaterad och omstartad. Vilket gjorde att den hade lite test kod i sig som gjorde att den uppdaterade lite oftare än tänkt.

På grund utav att jag bytte idé tänkte jag inte så mycket på något testramverk för automatiska tester i början av idén. Men nu i slutet känner jag att jag gärna vill testa på det, men är orolig om tiden räcker till för att studera ett nytt ramverk och skriva test-kod. Kanske ska fokusera på error-meddelanden istället?

Tyvärr är det något som går fel när jag ska köra corn på den publika servern. Och ibland kan den hitta npmet och ibland inte. Det gör att den bara uppdaterar en gång om dagen tills den stöter på detta felet då slutar den uppdatera.