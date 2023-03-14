## Sprintplanning & kennismaking opdrachtgever
> maandag 6 maart 2023

Vandaag begonnen we met een nieuwe sprint. We kregen de opdracht om een opdrachtgever uit te kiezen voor dit semester waaraan we gingen werken. Omdat mijn vorige opdrachtgever Vervoerregio Amsterdam was wist ik niet goed of ik daar weer voor wilde werken. Ik had voor mezelf een keuze uit drie opdrachtgevers gemaakt: Vervoerregio Amsterdam, de oba en een nieuwe genaamd UltiTV, een platform voor commentators van frisbee wedstrijden. Ik koos uiteindelijk voor de oba. 

Na de verdeling en het kiezen kwamen we samen met de opdrachtgever en bespraken we de opdracht. We hadden toegang gekregen tot een miro bord waar we interessante stukken layout van websites hadden gezet voor het ontwerp. Ook kregen we toegang tot de Rest API waar we info en kenmerken van boeken vandaan konden halen. Vervolgens had ik samen met Jalal de 

Achteraf gezien heb ik een goeie keuze gemaakt voor het kiezen voor de oba. 
Ik ben ervan overtuigd dat ik wat moois kan opzetten.

## Differentiatie
> dinsdag 7 maart 2023

## Workshop over Serverside en Templating.
> woensdag 8 maart 2023



## Differentiatie
> donderdag 9 maart 2023

## Code-review
> vrijdag 10 maart 2023

Deze vrijdag hadden we als afsluiting van de week een code review. Omdat `Node` nog vrij onbekend water voor mij is, was het een uitgelegen kans om mijn product bloot te stellen voor feedback.

Naast het ontvangen van Feedback had ik Danique uit Squad A geholpen haar data te fetchen. 
Ik ontdekte dat het statement in haar code ontbrak:

```js
async function fetchJson(url, payload = {}) {
	return await fetch(url, payload)
		.then((response) => response.json())
		.catch((error) => error);
}
```
Deze code bevat een functie die je kunt gebruiken om JSON-gegevens op te halen van een bepaalde url.

