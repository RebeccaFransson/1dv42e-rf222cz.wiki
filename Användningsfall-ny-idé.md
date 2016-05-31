##1. En icke registrerad användare loggar in
1. En icke registrerad användare öppnar applikationen
1. Applikationen visar start sidan för användaren och användaren får ett val att logga in med sin instagram
1. Användaren väljer att logga in
1. Auth0 ber användaren autentisera sig via Instagram
1. Auth0 tar användaren till Instagrams webbplats
1. Användaren authoriserar sig och tas tillbaka till applikationen
1. Applikationen visar en laddnings scen för användaren och ber användaren vänta ett par minuter medan den hämtar information
1. Applikationen visar sedan upp statistik för användaren om dess Instagram konto, ett popup-fönster kommer också förklara för användaren att den gärna får återkomma senare då vi hunnit samla ännu mer information om användarens Instagram.


##2. En redan registerad användare loggar in
1. En icke registrerad användare öppnar applikationen
1. Applikationen visar start sidan för användaren och användaren får ett val att logga in med sin instagram
1. Användaren väljer att logga in
1. Användaren är sparad i Localstorage och Auth0 talar om för användaren vilket konto användaren sist autentiserade sig med
1. Användaren authoriserar sig och tas tillbaka till applikationen
1. Applikationen visar en laddnings scen för användaren och ber användaren vänta ett par minuter medan den hämtar information
1. Applikationen visar redan upp statisk för användaren om dess Instagram konto, ett popup-fönster visas också för användaren där det står att den har samlat mer information sedan användarens första registrering.


##3. Användaren loggar ut
1. Användaren klickar på logga ut knappen
1. Applikationen tar användaren tillbaka till startsidan och visar inloggnings-knappen

##4. En användare som varit inaktiv en längre tid loggar in
1. Användaren klickar på login-knappen och autentiserar sig
1. När användaren loggar in presenteras information om hans statistik. Information som presenteras har applikationen samlat på. Applikationen har uppdaterat användarens statisk en gång i veckan fast än användaren varit inaktiv.