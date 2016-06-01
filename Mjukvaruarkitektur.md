#Mjukvaruarkitektur
Beslutet av teknik och arkitektur grundades på min önskning utveckla mina javascript-kunskaper. Jag valde därför att skriva min applikation i javascript på både servern och klienten. Men för att utveckla mina kunskaper valde jag att lägga till något nytt. Ett bibliotek till javascript som heter ´React.js´. 

React används för att bygga användargränsnitt och ses som vyn i MVC-arkitekturen. React är skapat utav Jordan Walke som arbetar på Facebook. Till React används ofta en arkitektur som heter ´FLUX´. Utifrån FLUX skapade Dan Abramov en annan arkitektur som heter ´Redux´. Redux skall vara något simplare än FLUX och är särskilt framtaget för att lätt debugga sin kod. 

Jag valde att använda min utav Redux i min applikation för att få en snyggare struktur på min kod och för att ´timetravelldebugging´ lät jättecoolt!

####Arkitektur flöde
![react-redux](https://camo.githubusercontent.com/83fef7601c50c8b025953579e5c5be3aa47ee51d/687474703a2f2f692e696d6775722e636f6d2f30756e68744e512e6a7067)

Flödet för min applikation ser ut som ovanstående. En användare sätter igång ett **event** när den tillexempel klickar på en knapp. **Reducern** kollar upp vilket **event** det är och tillför data till det nya `state`-objektet. I Redux så ändrar man aldrig applikationen `state` utan istället kopieras det gamla ´state´-objektet och **reducern** ändrar på det nya ´state´-objektet. På så sätt är det enkelt att se vad som har ändrat och du kan på så sätt lätt debugga din kod. När en **reducer** har skapat och ändrat den nya ´staten´ får **storen** reda på detta och uppdaterar **vyn**. 

####Lägga till funktionalitet
Om man vill lägga till en funktionalitet i applikationen gör man så som jag beskrivit i ovanstående stycke. Man skapar ett event och berättar vad som skall hända när eventet sätts igång i reducern. I Redux behövs bara en store som tar hand om all data i applikationen.
Om man vill lägga till en ny slide lägger man bara till react-koden för den i `app/components/StatisticsSlides.js`.

####Databasmodell
MongoDB är en noSQL databas och har inga relationer. 