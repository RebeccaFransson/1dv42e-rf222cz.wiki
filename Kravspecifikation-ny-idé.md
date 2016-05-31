### 1. Baskrav
Baskraven är de viktigaste kraven, och måste vara klara innan applikationen kan räknas som färdig.

|ID|Krav|Status|Tester|Prio.|Beroenden|
|----|-------|----------|----------|----|----------:|
|1.1|Inloggning-/utloggningsystem|Klart|[2.1, 2.3](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|Hög|-|
|1.2|Räkna ut statistik om användarens Instagram (Se punkt 2)|Klart|-|Hög|[2.12](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|
|1.3|Visa topp tre utav användarens populäraste bilder sedan 20 bilder|Klart|[2.9](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|Hög|-|
|1.4|Spara/uppdatera data om användaren i mongoDB|Klart|[2.4, 2.7](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|Hög|-|
|1.5|Hämta data om användaren från mongoDB|Klart|[2.5](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|Hög|-|
|1.6|Redux arkitektur|Klart|-|Hög|-|

### 2. Statistik krav
De statiska kraven har olika hög prioritet. Jag vill att applikationen ska ha minst tre utav dessa innan den kan räknas som färdig.

|ID|Krav|Status|Tester|Prio.|Beroenden|
|----|-------|----------|----------|----|----------:|
|2.1|Räkna ut användarens populäraste bilder|Klart|[2.9](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|Hög|-|
|2.2|Räkna ut tillökningen utav användarens bilder|Klart|[2.12](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|Hög|-|
|2.3|Räkna ut tillökningen utav användarens följare|Klart|[2.12](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|Hög|-|
|2.3|Räkna ut tillökningen utav den användaren följer|Klart|[2.12](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|Hög|-|
|2.4|Räkna ut användarens antal likes för de senaste 20 bilderna|Ej påbörjat|-|Medel|-|
|2.5|Räkna ut användarens mest populära taggar för de senaste 20 bilderna|Ej påbörjat|-|Medel|-|

### 3. Användarvänlighet och designkrav
|ID|Krav|Status|Prio.|Beroenden|Användartest|
|----|-------|---------|----------|----|------:|
|3.1|Inloggning/utloggning|Klart|Hög|1.1|[1.3](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|
|3.2|Statistiksida|Klart|Hög|1.2|[1.3](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|
|3.3|Grafer över samlad data|Klart|Hög|1.2|[1.3](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|
|3.4|Animerat flöde vid byte utav visad data|Klart|Hög|1.2, 3.3|[1.2, 2.9, 2.10](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|
|3.5|Grafer i olika färger|Klart|Hög|1.2, 3.3|[1.3](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|
|3.6|Laddnings scen|Klart|Hög||[1.4](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|
|3.7|Felmeddelanden|Påbörjat|Hög||[1.5](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|
|3.8|Info-sida|Klart|Hög||[1.1, 1.3](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|
|3.9|Ruta, t vänster, med profil-information|Klart|Hög||[2.11](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|

### 4. Funktionella extra-krav
|ID|Krav|Status|Tester|Prio.|Beroenden|
|----|-------|----------|----------|----|----------:|
|4.1|Servern uppdaterar sparad statistik en gång per vecka om anv. har varit inaktiv|Klart|[2.13](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|Hög|1.2, 1.4, 1.5|
|4.2|Felmeddelande när applikationen är offline|ej påbörjat||Medel|-|
|4.3|Visa användarens relationer|ej påbörjat|-|Låg|-|
|4.4|Knapp för att komplettera scrollen|Klart|-|Medel|[1.3](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|
|4.5|Spara data på serven så inga onödiga API anrop behövs göras|Klart|[2.15](https://github.com/RebeccaFransson/1dv42e-rf222cz/wiki/Testdokumentation)|Hög|1.2, 1.4, 1.5|
|4.6|Navigation mellan informationen|Ej påbörjat|-|Medel|-|
