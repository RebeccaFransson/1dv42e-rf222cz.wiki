#Publikt
Applikationen finns live på [denna länk](http://188.166.116.158:8080/)
Logga in på test användaren som ni fick på mail för att få se hela applikationen med exempeldata.

#Lokalt
Men om du vill prova applikationen på lokalt följder du följande steg:

1. Ladda ned projektet, [här](https://github.com/RebeccaFransson/1dv42e-rf222cz/archive/master.zip)
1. Packa upp zipen
1. Öppna någonsorts terminal i mappen, tex git bash
1. Kör `npm install` - för att ladda ned alla använda npms
1. Kör `npm run ww` - för att köra webpack watch som håller koll på förändringar i javascript koden och uppdaterar din React kod till ren javascript.
1. Kör `npm run serve` - som startar nodemon på servern så att den håller koll på server koden och startar om servern om koden förändras
1. Öppna sedan applikationen på [localhost:8080](http://localhost:8080/)

Applikationens databas är publik och därför behöver inte du starta någon Mongo databas.
Om du vill lära dig mer om hur du startar din egen Mongo databas hittar du installationshänvisningar på deras [hemsida](https://docs.mongodb.com/manual/installation/).

Du har möjlighet att lägga till testdata när du uppdaterar en användare, finns i filen `/server/controllers/usersController.js`

Tyvärr Kan du bara logga in med det tilldelade lnu instagram-kontot. Detta på grund utav att min Instagram-applikation bara är i sand-boxmode och man behöver inte inbjudan för att kunna få vara med i min sand-box.