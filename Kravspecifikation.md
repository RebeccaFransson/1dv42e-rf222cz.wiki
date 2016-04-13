### 1. Baskrav
|ID|Krav|Status|Tester|Prio.|Beroenden|
|----|-------|----------|----------|----|----------:|
|1.1|Inloggningssystem|Ej påbörjat|-|Hög|-|
|1.2|Spåra användaren mha GPS|Ej påbörjat|-|Hög|Nå mobilens GPS|
|1.3|Räkna ut statistik om en runda|Ej påbörjat|-|Hög|1.2|
|1.3.2|Antal km|Ej påbörjat|-|Hög||
|1.3.3|Antal minuter|Ej påbörjat|-|Hög||
|1.3.4|Antal minuter/km|Ej påbörjat|-|Hög||
|1.4|Söka på rundor|Ej påbörjat|-|Hög|2.2|
|1.4.2|Söka efter en/flera taggar|Ej påbörjat|-|Hög|2.2|
|1.4.3|Söka efter städer|Ej påbörjat|-|Hög|2.2|
|1.5|Jämföra olika användares statistik på samma runda|Ej påbörjat|-|Medel|1.3|

### 2. Funktionella krav
|ID|Krav|Status|Tester|Prio.|Beroenden|
|----|-------|----------|----------|----|----------:|
|2.1|Nå mobilens GPS|Ej påbörjat|-|Hög||
|2.2|Rundor sparas i databasen|Ej påbörjat|-|Hög|1.2|
|2.3|Användarens profil|Ej påbörjat|-|Hög|1.2|
|2.4|Hantera(CRUD) egna rundor|Ej påbörjat|-|Hög|1.2|

### 3. Användarvänlighet och designkrav
|ID|Krav|Status|Prio.|Beroenden|Användartest|
|----|-------|---------|----------|----|------:|
|3.1|Inloggningssida|Ej påbörjat|Hög|1.1||
|3.2|Navigering|Ej påbörjat|Hög|||
|3.3|Spårning på karta|Ej påbörjat|Hög|||
|3.4|Söka i databasen|Ej påbörjat|Hög|||
|3.5|Tabell med rundor|Ej påbörjat|Hög|||
|3.6|Användarens profil|Ej påbörjat|Hög|||

### 4. Funktionella extra-krav
|ID|Krav|Status|Tester|Prio.|Beroenden|
|----|-------|----------|----------|----|----------:|
|4.1|Räkna ut statistik om användaren|Ej påbörjat|-|Medel||
|4.1.2|Antal km totalt|Ej påbörjat|-|Hög||
|4.1.3|Antal km/vecka|Ej påbörjat|-|Medel||
|4.1.4|Antal minuter totalt|Ej påbörjat|-|Mede||