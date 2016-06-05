##Testrutiner
Mindre manuella tester utföra hela tiden under implementationens gång. När en större funktionalitet utförs ett större manuellt test som också dokumenteras. Ny dokumentation om utförda tester görs också när en funktionalitet har förändrats eller ett problem uppstått.

Användartester utförs och dokumenteras cirka en gång i veckan. Detta genom att låta en utomstående person testa applikationen och säga sina synpunkter.

En gång i veckan testas också alla dokumenterade manuella tester igen för att försäkra sig om att all implementerad funktionalitet fortfarande fungerar.

I kravspecifikationen kan man se om kravet har blivit testat och vilket krav som tillhör vilken test.

Jag hoppades på att kunna införa lite automatiserade tester också, men tyvärr blev det bort prioriterat då jag valde att fokusera på att få en bra applikation i första hand. Jag hade några problem i början av projektet när jag bytte idé som gjorde att jag inte satte igång med några automatiska tester i början av idén eftersom jag hellre ville sätta igång med applikationen.

##1 Användartester 
[Användningsfall](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Anv%C3%A4ndningsfall-ny-id%C3%A9)

#####1.1 About-sida - 2016-04-27
Applikationen testades utav Oscar Nordquist. Oscar har höga kunskaper om att använda sig utav datorer. Oscar studerar till webbprogrammerare på linneuniversitetet. Han är också intresserad utav design.

Jag frågade Oscar om han hade några synpunkter på min About-sida som skickas ner halvvägs från webbläsarfönstrets topp.
Oscar tyckte om knappen med pilen men tyckte istället att jag skulle låta about-sidan skickas ner hela vägen över hela webbläsarfönstret och göra det som är bakom suddigt. Detta ska implementeras denna veckan vid tid över.

#####1.2 Slides eller scroll - 2016-05-21
Applikationen testades utav Sara Petterson. Sara har en examen i marknads-ekonomi och har goda kunskaper om att använda sig utav datorer.

Jag frågade Sara om hon tyckte det var snyggt med slies för att presentera de olika graferna/informationen. Eller om det var snyggare att graferna/informationen presenterades för användaren när man scrollade ner i webbläsaren. Sara tyckte att scroll-effekterna gav applikationen en mer "instagram-känsla" och jag håller med henne. Detta löser troligtvis också mina problem med att graferna inte visas i enskilda slides.

#####1.3 Over-all - 2016-05-15
Användartestet gjordes med Oscar Nordquist igen. Jag frågade honom om följande: in och utloggning, laddningsscener, graferna, profil-rutan och en over-all-look.

Oscar tyckte applikationens helhet var hemmatrevligt. Han hade velat ha en animation på knappen som tar användaren upp och ner när knappen byter håll. Oscar tyckte informations-rutan hade blivit mycket bättre!

#####1.4 Laddnings scener - 2016-06-01
Användartestet gjordes med Oscar Nordquist igen.

Laddningscenerna tyckte han var simpla, han hade velat ha någon animation men han förstår att det är en laddningsscen och att det inte är första prioritering.

#####1.5 Felmeddelanden - 2016-06-02
Användartesten gjordes av Oscar Nordquist igen.

Han tyckte fel meddelandena var lagom stora med bra information till användaren. Han tyckte också jag skulle ha en ladda om sidan knapp så användaren vet vad den skall göra där näst. Denna knapp kommer dock att ha låg prioritet.

##2 Manuellatester
#####2.1 Inloggning
2016-04-25 - Testade att autentisera sig till Instagram genom Auth0. Det fungerade och användarens profil sparades i React State och applikationen visade inloggnings-sidan.
![save_profile](https://raw.githubusercontent.com/RebeccaFransson/1dv42e-rf222cz/master/Bilder/save_profile.png)

#####2.2 Användarens profil kommer över till servern
2016-05-02 - Testade att skicka över användarens profil till serven. Detta fungerade bäst med ett ajax-anrop med hjälp utav jQuery. jQuery användes då det redan var installerat.

#####2.3 Utloggning 
2016-05-05 - Testade att logga ut. När användaren klickar på logga ut knappen så raderas sessionStorage och det som är i state. Dock när man laddar om sidan efter en utloggning så loggas man in igen. Detta troligtvis för att det finns ett access_token i urlen som säger till Auth0 att logga in. Detta skall fixas i helgen - vecka 18.

2016-05-17 - Ändrade `window.location.hash` och på så sätt kunde användaren inte ladda om sidan och fortfarande ha kvar sitt token_id.
![logout](https://raw.githubusercontent.com/RebeccaFransson/1dv42e-rf222cz/master/Bilder/logout.png)

#####2.4 Spara profiler 
2016-05-10 - Användarens profil sparas i mongoDB när jag med hjälp utan paketet mongoose sparade data.

#####2.5 Hämta sparad data från mongodb. 
2016-05-10 - Användarens sparade profil och statistik hämtades från mongoDB med hjälp utav paketet mongoose.

2016-05-19 - Efter omstrukturering utav koden på serversidan fungerade ej test 2.5 längre. 

2016-05-20 - Efter att ha bytt ut några variabler som döptes om fungerar nu test 2.5 igen.

#####2.6 Promises 
2016-05-12 - Promises fungerar på:
* Hämta sparad användare
* Hämta information från API-anrop till Instagram

#####2.7 Uppdatera sparad användare 
2016-05-17 - Användarens uppdaterade profil sparas till databasen mongoDB med hjälp utav paketet mongoose.

2016-05-19 - Efter omstrukturering utav koden på serversidan fungerade ej test 2.7 längre.

2016-05-20 - Efter att ha bytt ut några variabler som döptes om fungerar nu test 2.7 igen. 

#####2.8 Spara användarens token
2016-05-10 - När användaren loggar in sparas dess id_token för Auth0 i React State.
![save_tokens](https://raw.githubusercontent.com/RebeccaFransson/1dv42e-rf222cz/master/Bilder/save_tokens.png)

2016-05-23 - Tog bort access_token som inte användes och sparar bara id_token i React Sate.

#####2.9 Hämta och skriv ut top tolv bilder
2016-05-17 - Serven frågar API om användarens bilder och räknar sedan ut vilka utav dem som är de tolv populäraste bilderna. Listan med de populäraste bidlerna skickas till klienten där bilderna först sparas i React State och skrivs sedan ut.
![save_stats](https://raw.githubusercontent.com/RebeccaFransson/1dv42e-rf222cz/master/Bilder/save_statistics.png)

2016-05-23 - Bytte till top tre istället.

#####2.9 Byt slide med knappar
2016-05-19 - Genom att klicka på nästa/föregående-knapparna ändras React State och en "slide" blir osynlig och en annan bli aktiv.
![toggle_prev_next](https://raw.githubusercontent.com/RebeccaFransson/1dv42e-rf222cz/master/Bilder/toggle_prev_next.png)

2016-05-22 - När byte från slides till scroll slutade byte utav data med knapp att fungera. 
2016-06-02 - Vid en mindre skärm fungerar inte knappen lika väl, då kan det hända att den inte tar användaren tollräckligt långt ner och användaren måste scrolla sista biten själv. 

#####2.10 Slide med graf
2016-05-20 - En slide med en test graf syns
![graf](https://raw.githubusercontent.com/RebeccaFransson/1dv42e-rf222cz/master/Bilder/graf.png)

2016-05-22 - Graferna är nu stylade och fungerar fortfarande att rendera ut.

#####2.11 Profil-ruta
2016-05-23 - Finns nu i vänstra hörnet och följer med användaren när den scrollar ned.

#####2.12 Räkna ut tillökningen utav användarens följare, bilder, följd av.
2016-05-25 - Applikationen uppdaterar användarens statistik och på så sätt samlas data i en array som sedan skrivs ut som en graf.

#####2.13 Servern uppdaterar statistik en gång i veckan
2016-05-25 - Servern uppdaterar nu statistik en gång i veckan(en gång om dagen vid tester)

2016-05-30 - Servern uppdaterade flera gånger per dag och förstörde databasen

2016-05-31 - Problemet med att servern uppdaterade flera gånger om dagen kom från npmet. Istället bytte jag npm och nu fingerar det fint

2016-06-04 - Servern uppdaterade inte datan igår den 3/6. Jag tror den gjorde det för att jag hade loggat in själv och uppdaterat den 2/6 väldigt sent på dagen, det gjorde att när den automatiska uppdateringen skulle ske den 3/6 hade det inte gått 24 timmar efter senaste uppdateringen. Jag vet inte om jag ska ändra antalet timmar eller fundera på en ny lösning till att räkna ut en dags skillnad mellan tiderna. Men eftersom funktionaliteten fortfarande uppdaterar en gång om dagen så låter jag det vara och byter uppdatering en gång om dagen till en gång i veckan så som det var tänkt från början.(Uppdatering en gång om dagen var bara nu i produktionen så att det enklare skulle gå att testa.)

2016-06-05 - Ändrade från 24h spann vid uppdateringar till att jämföra det sparade datumet till dagens datum och på så sätt kan det gå mindre än 24h mellan uppdateringarna men inte flera gånger per dag. Det finns också ett problem med cron-npmet, något som gör att den publika servern hittar den ibland och ibland inte. Istället för att använda ett npm kan jag istället skapa min egen schemalagda uppdatering, men det blir en fix som kommer göras under sommaren.
![notfindmodule](https://github.com/RebeccaFransson/1dv42e-rf222cz/blob/master/Bilder/notfindCRON.png)

#####2.14 Spara data på servern
2016-05-25 - Data sparas på servern med hjälp utav ett npm som fungerar som local-storage

#####2.15 Knappen för nästa slide
2016-05-31 - Ett tryck på pil-knappen tar användaren till nästa slide. När användaren är längst ned pekar pilen uppåt och ett tryck då tar användaren längst upp igen.


##Sluttester
**2016-06-04** - Gick igenom testerna _2.1_ till _2.15_ för att kontrollera att applikationen fungerade innan inlämning. Problem med test _2.13_ - läs mer längre upp på _2.13_.