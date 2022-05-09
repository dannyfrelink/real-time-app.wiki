## Week 1:

In de eerste week kreeg ik veel nieuwe informatie waar ik maar vrij weinig van begreep in het begin. Het werken met Sockets was één groot raadsel voor mij en het was allemaal een beetje overweldigend. Gelukkig begonnen we met een teamopdracht, zodat we elkaar allemaal een beetje konden helpen. Terwijl we ermee aan het werk waren, merkte ik dat de basis vrij goed te doen was. Ik merkte wel meteen dat het heel uitgebreid kan worden en dit echt nog maar 1% was.

Voor de tweede dag was het de bedoeling om nu zelf je eigen chatroom te maken. Hiervoor wilde ik als een soort herhaling, onze eerder geschreven code als team, niet letterlijk overnemen, maar opnieuw schrijven. Dit ging al een stuk soepeler dan de eerste keer, maar toch moest ik hier en daar nog even spieken hoe het ook alweer zat. Al met al begreep ik het al een stuk meer en kon ik grote stukken zeker uit mijn hoofd opschrijven.

## Week 2:

Voor deze week is het de bedoeling om te gaan beginnen aan de eindopdracht. Voor de eindopdracht wordt je redelijk vrijgelaten met wat je precies wilt maken, zolang het maar Realtime is en je gebruik maakt van een API. Het leek mij direct leuk om een spel te gaan maken. In eerste instantie was mijn idee om een spel van het bedrijf '999 Games' na te gaan maken. Justus raadde mij dit af, aangezien ik mij dan veel moest gaan focussen op het namaken van de kaarten van het spel, terwijl ik hier verder niet op wordt beoordeeld. Hij raadde aan op gebruik te maken van de [Deck of Cards API](https://deckofcardsapi.com/), zodat ik toch nog een vorm van een kaartspel kon maken. Gelukkig had ik in mijn schetsen ook al een spel met normale kaarten gemaakt, namelijk hoger of lager.

### Schetsen
![Schetsen ideeën](https://github.com/dannyfrelink/real-time-app/blob/main/public/images/sketches.jpg)

Verder kregen wij ook de opdracht om te werken aan Data Modeling. Wat dit precies is, wist ik niet en ik vond het dus ook moeilijk om hier mee te beginnen. Na wat onderzoek gedaan te hebben, kwam ik erachter dat het vooral draait om het in kaart brengen van de data die jij gebruikt. Hieronder valt dus de API waar je gebruik van maakt, maar ook de data die je zelf verzamelt van de gebruiker. Hieronder is de Data Modeling van mijn project te vinden.

### Data Modeling
![Data Modeling](https://github.com/dannyfrelink/real-time-app/blob/main/public/images/data-modeling.jpg)

Wanneer dit allemaal klaar was, had ik nog wat tijd over om ook aan mijn code te werken. Ik begon met het ophalen van de data uit mijn gekozen API, zodat ik wist hoe deze data eruit zag. Vervolgens ging ik verder met het weergeven van de data op mijn pagina. Toen alle content op de pagina stond, kon ik ook nog werken aan de styling van mijn spel. Tot slot heb ik ook nog gewerkt aan de functionaliteiten van mijn spel door de kaarten te tonen wanneer de gebruiker koos voor hoger of lager. Vervolgens verwijder ik de oude kaart, zodat er verder gespeeld kan worden.

## Week 3:

In deze week probeer ik alle functionele onderdelen van mijn applicatie werkend te krijgen. Voor nu werkt mijn hoger/lager spel eigenlijk alleen als je dit in je eentje speelt, maar je wilt dit uiteraard in grotere groepen kunnen spelen. Ik ga nadenken over wat de beste groepsgrootte zal zijn voor het spelen van hoger/lager. Ik kom uit op een maximale grootte van 4 personen. Om deze maximale hoeveelheid mee te geven, wil ik gebruik gaan maken van `rooms` van `socket.io`. Ik heb nog geen idee hoe dit werkt dus ik begin met het één en ander hierover op te zoeken.

Ik kijk verschillende tutorials over hoe je moet werken met rooms, maar merk dat ik de theorie lastig te begrijpen vind. Doordat ik het niet goed begrijp door er alleen naar te kijken, besluit ik om mee te typen en het direct toe te passen op mijn project. Ik kom er gauw achter dat dit toch lastiger is dan ik dacht. Uiteraard kan je niet klakkeloos alles overtypen uit de tutorials, aangezien het niet hetzelfde project is. Hierdoor moet ik zelf de theorie van rooms gaan toepassen, maar zoals ik eerder al aangaf, begrijp ik hier weinig van. Ik besluit om hulp te vragen aan Justus en hij geeft aan dat ik beter eerst kan proberen om de theorie goed te begrijpen, voordat ik het toepas op mijn project. Aangezien ik al in de laatste week zit, besluit ik om rooms voor nu te laten zitten en mij te focussen op het werkend maken van mijn applicatie voor meerdere spelers (zonder een maximale hoeveelheid).

### Voorbeeld probeersel Socket Rooms:

```js
    socket.on('join-room', () => {
        socket.join(room)
    })

    socket.on('new-user', (username) => {
        if (counterUsers > 4) {
            counterRooms++
            counterUsers = 1
        }
        room = `room${counterRooms}`
        const user = {
            [counterRooms]: {
                [counterUsers]: {
                    username,
                    id: socket.id
                }
            }
        }
        users.push(user)
        socket.to(room).emit('joined-room', users)
        counterUsers++
    })
```

Een belangrijke functionaliteit voor mijn applicatie is dat de gebruikers telkens pas hoger of lager kunnen kiezen wanneer zij de beurt hebben gekregen. Ik moet er dus voor zorgen dat wanneer het spel begint, de eerste gebruiker de beurt heeft. Wanneer hij of zij de keuze heeft gemaakt, is zijn of haar beurt voorbij en is de volgende gebruiker aan de beurt. De eerste gebruiker heeft nu niet meer de mogelijkheid om op de knoppen te klikken. Om hiervoor te zorgen, moet ik alle gebruikers met een connectie aan een array toevoegen. Vervolgens moet ik door deze array heen loopen om iedereen om de beurt een beurt te geven.

Helaas gaat er van alles compleet verkeerd en krijg ik het niet voor elkaar om de gebruikers fatsoenlijk in een array te krijgen. Ik besluit wederom naar Justus te stappen en ook tot zijn verbazing, is er iets geks aan de hand. Ieder tabblad zou een aparte socket connectie moeten maken en wanneer dit tabblad wordt refresht, zou het dezelfde `socket.id` behouden. Echter geeft mijn applicatie bij iedere keer refreshen telkens een nieuwe socket.id terug. Ook worden er bij de eerste refresh op de pagina meerdere socket verbindingen weergegeven. Dit houdt dus in dat wanneer ik de socket.id's toe wil voegen aan de array voor gebruikers, ik ook de onzinnige id's in mijn array krijg.

## Bronnen:
* https://www.ibm.com/cloud/learn/data-modeling

#### tutorials rooms:
* https://www.youtube.com/watch?v=xlHP13tWnuc
* https://www.youtube.com/watch?v=NwHq1-FkQpU
* https://www.youtube.com/watch?v=o8x-nLc-V4o&t=647s