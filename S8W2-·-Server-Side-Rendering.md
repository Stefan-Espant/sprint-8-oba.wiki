## Sprintplanning & kennismaking opdrachtgever
> maandag 6 maart 2023

Vandaag begonnen we met een nieuwe sprint. We kregen de opdracht om een opdrachtgever uit te kiezen voor dit semester waaraan we gingen werken. Omdat mijn vorige opdrachtgever Vervoerregio Amsterdam was wist ik niet goed of ik daar weer voor wilde werken. Ik had voor mezelf een keuze uit drie opdrachtgevers gemaakt: Vervoerregio Amsterdam, de oba en een nieuwe genaamd UltiTV, een platform voor commentators van frisbee wedstrijden. Ik koos uiteindelijk voor de oba. 

Na de verdeling en het kiezen kwamen we samen met de opdrachtgever en bespraken we de opdracht. We hadden toegang gekregen tot een miro bord waar we interessante stukken layout van websites hadden gezet voor het ontwerp. Ook kregen we toegang tot de Rest API waar we info en kenmerken van boeken vandaan konden halen. Vervolgens had ik samen met Jalal de debriefing opgemaakt en geüpload. 

Achteraf gezien heb ik een goeie keuze gemaakt voor het kiezen voor de oba. 
Ik ben ervan overtuigd dat ik wat moois kan opzetten. Tijdens de briefing had ik zelf geen vragen die ik kon stellen aan de opdrachtgever. 

## Differentiatie
> dinsdag 7 maart 2023

Op deze dinsdag heb ik vanuit huis gewerkt aan de site. 
Nadat de debriefing geüpload was, had ik maandag al schetsen gemaakt. Vandaag had ik in Figma een mobiel ontwerp opgemaakt die verduidelijking zou maken voor het uiteindelijke resultaat. Tijdens het ontwerpen heb ik de huisstijl goed gehanteerd. Zo bevatte het Figma ontwerp de kleuren, de typografie en de feeling van de oba waar ik rekening mee hield. 

Het schetsen en ontwerpen ging vlot. Ik heb er niet te veel op gefocust tijdens de sprint om twee redenen:
1. De oba heeft een realitief eenvoudige huisstijl
2. Er meer ruimte ligt om te groeien in het server-side programmeren. 

Datgene dat ik ontworpen heb bied een goeie basis om mee te ontwikkelen.

## Workshop over Serverside en Templating.
> woensdag 8 maart 2023

Woensdag woonde ik een college bij over het inladen van JSON data vanuit een REST API. 
Dit was erg interessant voor mijn overzichtspagina waarin ik mijn boeken kon presenteren. 

## Differentiatie
> donderdag 9 maart 2023

Vandaag heb ik de twee pagina's klaargemaakt voor de code & design review van vrijdag. Voor de detailpagina was het gelukt om hard-coded de data uit het eerste JSON object te tonen. Zo heb ik doormiddel van selecteren en het aangeven met Square Brackets [] en met een nummer om een object uit een JSON array te tonen. 

Zo had ik de volgende code geschreven:

```html
    <section class="item-view">
            <div>
                <img src="<%= results[0].coverimages[0] %>" alt="" />
                <img src="<%= results[0].coverimages[1] %>" alt="" />
            </div>
            <div>
                <h1><%= results[0].titles[0] %></h1>
                <h2>Over het boek</h2>
                <ul>
                    <li>Schrijver: <%= results[0].authors[0] %></li>
                    <li>ISBN: <%= results[0].isbn %></li>
                    <li>Uitgever: <%= results[0].publisher %></li>
                    <li>Genre: <%= results[0]['subject-topical'][2] %></li>
                    <li>Taal: <%= results[0].languages %></li>
                </ul>
                    <h2>Samenvatting</h2>
                <p> <%= results[0].summaries[0] %></p>
            </div>
        </div>

    </section>
```

Ik ben trots op dit resultaat. Zo heb ik tenminste iets weer te geven voor vrijdag.
Ik hoop komende dagen de detailpagina dynamisch te maken dat die per boek een aparte pagina genereert.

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

Ik ben trots dat ik Danique heb weten te helpen. 

Tot slot kregen we die dag ook een presentatie door alle tweedejaars studenten. Zij liepen stage momenteel en lieten zien waar zij mee bezig waren. Mooie projecten wat ze presenteerde en een enkeling was zelfs state-of-the-art te noemen. 
