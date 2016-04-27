#Iteration 3 v. 15 **Elaboration**
|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|Krav|
|----|-------|------|----------:|----------:|---:|
|Studera|Testramverk|Påbörjat|3 h|1 h||
|Implementation|Inloggningssystem|Påbörjat|8 h|20 h|[1.1](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Design|Inloggningssystem|Ej påbörjat|4 h| h|[3.1](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Dokumentation|Domänmodell|Ej påbörjat|1 h| h||
|Dokumentation|Databasmodell|Ej påbörjat|0.5 h| h||
|Dokumentation|Klassdiagram|Ej påbörjat|1 h| h||
|Dokumentation|Skissa prototyp|Påbörjat|2 h|1 h||
|Dokumentation|Kravspecifikation|Påbörjat|Oplanerat|0.5 h||
|Dokumentation|Planera nästa iteration|Klart|1 h|0.5 h||
|Dokumentation|Skriva ny vision|Klart|Oplanerat|2 h||
|**Sammanlagt**|||**20 h**|**25 h**|

###Mål
* Första skissen på domänmodell, databasmodell och klassdiagram skall skapas
* Skiss på prototyp skall skapas
* Kolla olika testramverk för att se om jag vill använda mig utav något
* Säkerhetställa riskerna och uppdatera dem
* Påbörja inloggningssystem med Facebook API

###Avvikelser
När jag påbörjade inloggningssidan började jag med att registrera min app på facebook så jag kunde få använda deras API. Dock hade jag problem att få en key hash från windows som var tvungen att lämnas till facebook för att kunna registera en applikation.
När jag sedan sklle installera ett npm för att underlätta facebook-login uppstod ett till problem. Tydligen supportar inte windows filvägar som är längre 240 karaktäreorde som gjorde att jag inte kunde bygga appen med detta npm. Om jag sedan gjorde jag något åt detta kom bara fler problem och errors. Istället avinstallarade jag detta npm och letade efter ett nytt login-npm.
Efter jag hade avinstallerat detta login-npm så fanns det fortfarande ändrade filer som gjorde att jag inte längre kunde bygga mitt projekt. Eftersom jag inte kommit så långt valde jag att skapa ett nytt react-native proejtk och brja om. Men detta gick inte heller att bygga. Efter mycket googlande visade sig att jag var tvungen att ändra min ANDROID_HOME variabel IGEN! Allt detta tog en hel dags arbete...
Hittade sedan ett annat npm som hjälpe till med auth för facebook. Efter en dags arbete att försöka lösa en osynlig knapp som antagligen uppstod för att detta npm inte var tillräckligt anpassat för android.

#Byte utav projekt idé
Oddsen att jag lyckas med en react-native appliktion till android som är skriven på windows är tydligen riktigt låga. Utvecklingen för android applikationer med react-native har inte kommit så långt än och verkligen inte på en windows-maskin. Detta borde jag kollat upp tidigare. Men efter 3 veckors arbete och inte mer än en "hello world" applikation så har jag bestämt mig för att byta projekt-idé. Detta för att jag hellre vill ha en slutprodukt som jag är stolt över, och faktiskt har haft kul under projektets gång, än en halvtasktig applikation som jag stressat och slitit av mig håret på grund utav. 
Denna veckan hade som fokus att minska riskerna med projektet. Istället inträffade dem största risker som hade störst påverkan på mitt projekt. Jag försöker se det som en bra sak att jag la märket till detta i tid istället för att vara ledsen att jag misslyckades. `Sometimes you win, sometimes you learn`
 
#Iteration 4 v. 16 **Elaboration**
|Uppgift|Detaljer|Status|Skattad tid|Verklig tid|Krav|
|----|-------|------|----------:|----------:|---:|
|Studera|Flux, Redux|Klart|3 h|3 h||
|Implementera|Redux|Klart|Oplanerat|2 h|[1.5](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Implementation|Inloggningssystem|Klart|8 h|2 h|[1.1](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Implementation|Utloggning|Påbörjat|Oplanerat|2 h|[1.1](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Design|About-sida|Klart|Oplanerat|4 h|[3.7](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Design|Inloggningssystem|Påbörjat|4 h|2.5 h|[3.1](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Kravspecifikation)|
|Dokumentation|Skissa prototyp|Ej påbörjat|1 h| h||
|Dokumentation|Projektplan|Klart|2 h|1 h||
|Dokumentation|Tekniskspecifikation|Klart|1 h|1 h||
|Dokumentation|Användningsfall|Klart|1 h|1.5 h||
|Dokumentation|Kravspecifikation|Klart|2 h|2 h||
|Dokumentation|Planera nästa iteration|Klart|1 h|1 h||
|**Sammanlagt**|||**23 h**|**22 h**|

###Mål
* Komma igång med nya projektet

###Avvikelser
Stod inte ut med att jag var tvungen att skriva in kommandot "gulp" varje gång jag hade förändrat något i min kod. Därför gick jag tillbaka till webpack, dock fungerade detta inte med Auth0, men efter lite googlande löste jag det genom att lägga till några nya npm.

Studerade mycket Redux för att få en bra arkitektur på mitt projekt, såg en [tuturial video](https://www.youtube.com/playlist?list=PLQDnxXqV213JJFtDaG0aE9vqvp6Wm7nBg) på youtube. Då jag hade tid över från inloggniings-sidan valde jag att implementera Redux också. Detta gjorde jag samtidigt som jag följde youtube-serien. 

Jag påbörjade också utloggningen, den skulle inte vara så svår. Men det finns en bugg i den där efter x-antal omladdningar utav sidan så kommer på något vis Auth0 ihåg vilken Instagram som användaren har loggat in med på datorn och loggar in användaren igen.

När jag påbörjade designen så fastade jag vid animationerna på About-sidan. Jag är ingen webbdesigner och det märks men det är något jag vill lära mig och därför ska jag använda en del animationer i mitt projekt.

