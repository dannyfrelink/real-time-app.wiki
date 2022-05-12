## Week 1:

In de eerste week kreeg ik veel nieuwe informatie waar ik maar vrij weinig van begreep in het begin. Het werken met Sockets was één groot raadsel voor mij en het was allemaal een beetje overweldigend. Gelukkig begonnen we met een teamopdracht, zodat we elkaar allemaal een beetje konden helpen. Terwijl we ermee aan het werk waren, merkte ik dat de basis vrij goed te doen was. Ik merkte wel meteen dat het heel uitgebreid kan worden en dit echt nog maar 1% was.

Voor de tweede dag was het de bedoeling om nu zelf je eigen chatroom te maken. Hiervoor wilde ik als een soort herhaling, onze eerder geschreven code als team, niet letterlijk overnemen, maar opnieuw schrijven. Dit ging al een stuk soepeler dan de eerste keer, maar toch moest ik hier en daar nog even spieken hoe het ook alweer zat. Al met al begreep ik het al een stuk meer en kon ik grote stukken zeker uit mijn hoofd opschrijven.

## Week 2:

Voor deze week is het de bedoeling om te gaan beginnen aan de eindopdracht. Voor de eindopdracht wordt je redelijk vrijgelaten met wat je precies wilt maken, zolang het maar Realtime is en je gebruik maakt van een API. Het leek mij direct leuk om een spel te gaan maken. In eerste instantie was mijn idee om een spel van het bedrijf '999 Games' na te gaan maken. Justus raadde mij dit af, aangezien ik mij dan veel moest gaan focussen op het namaken van de kaarten van het spel, terwijl ik hier verder niet op wordt beoordeeld. Hij raadde aan op gebruik te maken van de [Deck of Cards API](https://deckofcardsapi.com/), zodat ik toch nog een vorm van een kaartspel kon maken. Gelukkig had ik in mijn schetsen ook al een spel met normale kaarten gemaakt, namelijk hoger of lager.

### Schetsen:
![Schetsen ideeën](https://github.com/dannyfrelink/real-time-app/blob/main/public/images/sketches.jpg)

Verder kregen wij ook de opdracht om te werken aan Data Modeling. Wat dit precies is, wist ik niet en ik vond het dus ook moeilijk om hier mee te beginnen. Na wat onderzoek gedaan te hebben, kwam ik erachter dat het vooral draait om het in kaart brengen van de data die jij gebruikt. Hieronder valt dus de API waar je gebruik van maakt, maar ook de data die je zelf verzamelt van de gebruiker. Hieronder is de Data Modeling van mijn project te vinden.

### Data Modeling:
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

Na lang vechten met dit probleem, krijg ik uiteindelijk het voor elkaar om de users in een object te krijgen. Het belangrijkste hierbij is dat ik er nu voor zorg dat de users verwijderd worden als de socket disconnect. Aangezien de socket meerdere keren connect en disconnect, werden er telkens meerdere toegevoegd. Door de users die disconnecten weer te verwijderen, blijven alleen de users die nog actief zijn in mijn object over.

Met alle users in een object kan ik eindelijk beginnen aan het om de beurt de beurt geven aan alle users. Hiervoor maak ik gebruik van een counter die telkens na het maken van een keuze tussen hoger of lager, de counter 1 omhoog gaat. Wanneer de counter gelijk is aan het aantal users op dat moment, wordt de counter gereset. Hierdoor komt de eerste user in het object weer opnieuw aan de beurt. Op het einde geef ik de speler die op dit moment aan de beurt is mee aan een `io.emit`, zodat ik deze client-side tot mijn beschikking heb. Hieronder is de code te zien van mijn counter.

```js
socket.on('pass-turn', () => {
    turn += 1;
    if (turn === Object.keys(users).length) {
        turn = 0;
    }
    io.emit('turn', Object.keys(users)[turn]);
});
```

Zoals ik al zei, heb ik nu de speler die aan de beurt is, client-side tot mijn beschikking. Dit zorgt ervoor dat ik de buttons kan disabelen voor de spelers die niet aan de beurt zijn. Dit doe ik door te kijken of het `id` van de speler die aan de beurt is, gelijk is aan de `socket.id` van de browser waar je in speelt. Als dit zo is, is de speler aan de beurt en anders moet de user op zijn of haar beurt wachten. Hieronder is de code voor deze check te vinden.

```js
socket.on('turn', (id) => {
    if (socket.id !== id) {
        headerText.textContent = 'Please wait for your opponents turn';
        higherLowerButtons.forEach(button => {
            button.disabled = true;
        });
    } else {
        headerText.textContent = 'Time to make your guess';
        higherLowerButtons.forEach(button => {
            button.disabled = false
        });
    }
}
```

Aangezien hoger of lager een spel is waarbij je het goed of fout kan hebben, is een vorm van een puntensysteem handig om toe te voegen. Hiervoor voeg ik een check toe waarbij gekeken wordt of de gemaakte keuze correct of incorrect is. Wanneer de keuze correct is, wordt er een punt toegevoegd aan de user die de keuze heeft gemaakt. Wanneer het incorrect is, wordt er niks gedaan met de punten. Hieronder is de check en het toevoegen van de punten te vinden.

```js
socket.on('card-choice', (choice) => {
    if (cardsData) {
        const values = {
            valueBase: cardsData[0].value,
            valueGuess: cardsData[1].value
        }
        const correctGuess = (choice.choice === 'higher' && values.valueGuess >= values.valueBase) || (choice.choice === 'lower' && values.valueGuess <= values.valueBase);
        if (correctGuess) {
            Object.keys(users).filter(user => {
                if (user == choice.id) {
                    users[user]++;
                }
            });
        }

        cardsData.shift();
        io.emit('card-choice', choice, cardsData, values);
    }
});
```

Om de scores voor de users zichtbaar te maken, vond ik het zinvol om een scorebord toe te voegen. Hiervoor heb ik een `ol` aangemaakt. Hierin  maak ik voor iedere user een `li` aan en zet ik hierin hun id en het aantal punten dat zij hebben. Doordat de gebruiker dit id niet zelf heeft gekozen, vermeld ik ook op het scherm welk id van hen is. In het scorebord zorg ik er ook voor dat hun score er meer uitspringt dan die van de tegenstanders. Aangezien een scorebord vaak van hoog naar laag loopt, voeg ik ook nog een sortering toe van de users gebaseerd op het aantal punten wat zij hebben. Zo komt degene met de hoogste score ook daadwerkelijk op nummer 1.

```js
const sortedUsers = Object.entries(users)
    .sort(([, a], [, b]) => b - a)
    .reduce((r, [k, v]) => ({ ...r, [k]: v }), {});

scoreboard.textContent = '';
Object.entries(sortedUsers)
    .forEach(user => {
        const userScore = document.createElement('li');
        userScore.textContent = `${user[0]}: ${user[1]}`;
        if (user[0] === socket.id) {
            userScore.classList.add('player');
        }
        scoreboard.appendChild(userScore);
    });
```

Uiteraard komt er aan ieder spel uiteindelijk een eind en moet er dus een winnaar bekend gemaakt worden. Voor mijn applicatie zijn er 52 kaarten. Wanneer deze 52 kaarten op zijn, is het spel dus afgelopen. Op dat moment krijgen de spelers een pop-up in hun scherm te zien waarin staat of zij hebben gewonnen of verloren. Dit wilde ik eerst doen door de nummer 1 op het scorebord te pakken. Echter kan het ook zijn dat meerdere spelers hetzelfde aantal punten hebben en dus gelijk spelen. In dit geval moeten deze allemaal de tekst krijgen dat zij hebben gewonnen. Iedereen met een lagere score krijgt bericht van dat zij hebben verloren. Ook voeg ik een `play again` knop toe waarmee de gebruikers gemakkelijk weer een nieuw spel kunnen beginnen.

### Sever side:
```js
if (cardsData.length === 1) {
    io.emit('game-finished', sortedUsers);
    fetchCards();
}
```

### Client side:
```js
socket.on('game-finished', scores => {
    finishPopUp.classList.remove('hidden');
    scoreKeys = Object.keys(scores);
    scoreValues = Object.values(scores);

    scoreKeys.forEach(key => {
        if (scores[key] === scoreValues[0]) {
            if (socket.id === key) {
                finishedMessageTitle.textContent = 'Yess! You totally rocked this game!';
            }
        }
    });
});
```

Ik merk ook dat er nog een paar dingen niet helemaal zijn zoals ik ze wil hebben. Zo heb ik na het begin helemaal niks meer veranderd aan het startscherm. Voor nu liet ik de gebruikers hun naam invullen. Echter gebruik ik deze nergens en dus besluit ik om gewoon een titel en startknop op het beginscherm te zetten. Ook wil ik de spelers feedback geven van de gemaakte keuze tussen hoger of lager. Anders heeft de tegenstander namelijk geen idee of de tegenstander voor hoger of lager heeft gekozen. Tot slot voeg ik nog wat styling toe aan mijn disabled buttons, zodat de gebruiker beter begrijpt dat het niet hun beurt is.

### Data Modeling v2:

We kregen de opdracht om opnieuw een Data Modeling te maken van onze applicatie. Dit keer is het de bedoeling dat deze een stuk dieper ingaat op het dataverkeer van jouw applicatie. Hiervoor heb ik mijn applicatie als eerst opgesplitst in drie onderdelen, namelijk de client, de server en de API. Vervolgens ben ik gaan weergeven wat voor interactie er tussen deze onderdelen plaatsvind. Wanneer dit klaar was ben ik gaan weergeven wat de opgeslagen data is na dit data verkeer. Tot slot ben ik de interactie van de client gaan weergeven. Om duidelijk te maken wat wat is, heb ik een kleine legenda toegevoegd om dit te verduidelijken.

![Data Modeling v2](https://github.com/dannyfrelink/real-time-app/blob/main/public/images/data-modeling-v2.jpg)

## Eindproduct:

![Beginscherm](https://github.com/dannyfrelink/real-time-app/blob/main/public/images/home-screen.png)
![Spel scherm 1](https://github.com/dannyfrelink/real-time-app/blob/main/public/images/game1.png)
![Spel scherm 2](https://github.com/dannyfrelink/real-time-app/blob/main/public/images/game2.png)
![Einde pop-up (gewonnen)](https://github.com/dannyfrelink/real-time-app/blob/main/public/images/won-message.png)
![Einde pop-up (verloren)](https://github.com/dannyfrelink/real-time-app/blob/main/public/images/lost-message.png)