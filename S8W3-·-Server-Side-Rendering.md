## Workshop refactoren
> maandag 13 maart 2023

De laatste week van deze sprint startten we met een college over het refactoren van de gemaakte code. Bijvoorbeeld het opslaan van parameters url in verschillende variabelen om zo de code leesbaar te houden of het versleutelen van gevoelige autorisatie. Dit pastte ik ook toe in mijn code. Zo maakte ik een gitignore bestand aan om de node_modules te negeren dat ze op Github komen te staan.

Ik merk sinds we met data werken dat de privacy een grotere rol begint te krijgen. Ik ben me hiervan steeds bewuster en probeer telkens weer dit goed toe te passen in mijn werk. 

## Differentiatie
> dinsdag 14 maart 2023

Deze dinsdag liep ik compleet vast met het dynamisch maken van mijn code. 
Ik wilde na aanleiding van vorige week mijn detailpagina dynamisch maken en stelde een vraag hierover in Github. 

<img width="360" alt="Schermafbeelding 2023-03-16 om 14 31 21" src="https://user-images.githubusercontent.com/89298385/225632564-ed689041-4c95-4e7a-b43c-a373a7cadaa7.png">

Mijn klasgenoot Elina was de enige die antwoorde met een oplossingscode of dat misschien kon helpen.
Ze stuurde het volgende:
```js
<!-- in je ejs file zet je een anchor tag met deze href om je element: 
ejs pagina + de slug van je boek die als het goed is in de api staat -->
<a href="<%= "book/" + book.slug %>"> 
 app.get("/book/:id", async (req, res)=>{
    //base url van je api
    const booksBaseUrl = ""
    //kijkt naar welke slug requested is
    const bookSlug = req.params.id
    //url van individuele boek
    const bookUrl = booksBaseUrl + bookSlug
    //fetched die url
    const data = await fetch(bookUrl)
    .then(response => response.json())
    .catch(err => err)
    //rendered "book.ejs" (in die file maak je dus de pagina voor je individuele boek)
    res.render("book", data)
}) 
```

Vandaag lukte het niet om mijn code werkend te krijgen en probeer het morgen opnieuw met de hulp van andere studenten of docenten.

## Wrap-up & Talk JS essentials
> woensdag 15 maart 2023

Op woensdag werd de focus weer gelegd op het opleveren van het project. Zo haalde ik diverse stukken code weg die in een comment gestopt waren. Ook werden er voorbeelden getoond tijdens het college wie goed zijn of haar bewijslast liet zien. Dit kwam goed overeen wat ik in het eerste semester had uitgevoerd. 

Voor mij geld vanaf nu ook dat het niet maakt hoeveel code er staat. Vanaf nu documenteer ik onmiddelijk al een reeks informatie. 
Bewijslast is vanaf nu net zo belangrijk weer als het coderen. Ondanks dat server-side coderen een vak apart is. 

## Differentiatie & Girl talk
> donderdag 16 maart 2023

Vandaag heb ik de laatste documentatie afgerond. Zo heb ik de Readme opgemaakt en de laatste info in de wiki aangevuld.

## Retrospect
> vrijdag 17 maart 2023

De retrospect begonnen we met een workshop. Ook mocht ik voor de tribe vertellen hoe de Girl talk was. 
Ik was de enige student en vertelde wat er was vertelt en door wie. Dit waren geen onbekende omdat veel docenten van hun gehoord hadden. 

<img width="360" alt="Schermafbeelding 2023-04-03 om 12 07 00" src="https://user-images.githubusercontent.com/89298385/229479858-a521fb71-e127-4445-91ed-5bb8f4094501.png">



