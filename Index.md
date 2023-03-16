## Analyseren

Voor het analyseren heb ik een debriefing opgemaakt. Daarnaast hadden we met de opdrachtgever een Miro ingevuld. 
Hierin hadden we verschillende stukken layout in geplaatst die interessant waren voor het ontwerp.

[Ga naar het miro bord](https://miro.com/app/board/uXjVPhXSEp0=/)

<img width="1440" alt="Schermafbeelding 2023-03-15 om 11 54 02" src="https://user-images.githubusercontent.com/89298385/225288211-c79fa83a-402a-4363-9237-3c6a3b51c90b.png">

## Ontwerpen

Voor het schetsen heb ik een aantal schetsen op mobiel gemaakt. 
Het geeft al een goed beeld hoe de overzichtspagina eruit komt te zien. 

<img width="540" alt="Schermafbeelding 2023-03-15 om 21 18 23" src="https://user-images.githubusercontent.com/89298385/225432428-64a519a4-9a92-4ba1-a40a-04e0d3c0a041.png">

<img width="540" alt="Schermafbeelding 2023-03-15 om 21 18 31" src="https://user-images.githubusercontent.com/89298385/225432457-b0ba84d5-2edd-4ec5-a528-0eeefb9a5221.png">

Ook had ik een schets op gemaakt hoe de details van een enkel boek op een pagina getoond kunnen wo
<img width="540" alt="Schermafbeelding 2023-03-16 om 14 46 49" src="https://user-images.githubusercontent.com/89298385/225636922-56c58e71-db06-4454-9145-3a91a49e89ae.png">
rden.


Tot slot heb ik naast diverse schetsen een mobiel figma ontwerp gebouwd.  
[Figma mobiel ontwerp](https://www.figma.com/file/CqzWrwT7Gr8DsulpTsSZas/oba-mobiel-ontwerp?node-id=0%3A1&t=9TmFERxkYwxuJaEy-1)

## Bouwen

Voor het bouwen heb ik twee pagina's gebouwd voor de overzichtspagina en de detailpagina. 
De overzichtspagina laad de boeken in op de volgende manier:

```html
	<section class="items">
    <!-- Laad de resultaten in en genereert diverse articles met content -->
		<% results.forEach(result => { %>
		<article>
          <!-- Laad de eerste afbeelding met een titel als alternatieve tekst -->
			<img
				src=" <%= result.coverimages %> "
				alt="<%= result.titles %>"
			/>
      <!-- Laad de titel van het boek in -->
			<h2><%= result.titles[0] %></h2>
      <!-- Laad de schrijver van het boek in -->
			<h3><%= result.authors[0] %></h3>
			<div>
        <!-- Genereert een link met unieke content van het boek in. -->
        <a href="/book?resultIsbn<%= result.isbn %>">bekijk exemplaar</a>
			</div>
		</article>
		<% }); %>
	</section>
```

De detailpagina laadt de informatie van een boek op de volgende manier in.

```html
	<section class="item-view">
		<div>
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
			<p><%= results[0].summaries[0] %></p>
		</div>
	</section>
``` 

Ik heb met node de url opgedeeld in variabelen.

```js
// Opdeling de URL
const url = "https://zoeken.oba.nl/api/v1/search/";
const urlSearch = "?q=";
const urlDefault = "boek";
const urlKey =
	"&authorization=1e19898c87464e239192c8bfe422f280";
const urlOutput = "&refine=true&output=json";
```
De url bracht ik daarna samen in een variabel genaamd `booksUrl`. 
Met een camelCase opmaak. 

```js
const booksUrl =
	url + urlSearch + urlDefault + urlKey + urlOutput;
```


## Integreren
Voor het integreren heb ik mijn site op Cyclic geüpload. 

## Testen
Het testen heb ik `lighthouse` gebruikt om `performance` te testen en `accessibility`. Daaruit kwamen de volgende resutaten:

![Schermafbeelding 2023-03-15 om 21 04 27](https://user-images.githubusercontent.com/89298385/225430413-9c3e32e6-4579-4657-ba37-a77073afa461.png)

### Performance

Performance lijkt wederom een resultaat van 100 te hebben. Het lijkt dat de data goed word ingeladen. Ik hoop dat de in de nabije toekomst duidelijk word waar de website op word getest als het gaat om performance.

![Schermafbeelding 2023-03-15 om 21 04 33](https://user-images.githubusercontent.com/89298385/225430680-74001304-6f43-42a8-861a-fa32c9ae50a7.png)

### Accessibility

Toegankelijkheid heeft nog wat verbeteringen in het begin. Het gaat dan voornamelijk om interactieve elementen. 
Zo hebben ze nog niet veel toegankelijke namen.

![Schermafbeelding 2023-03-15 om 21 06 27](https://user-images.githubusercontent.com/89298385/225431314-65b7491c-a638-4918-af28-4e563781e93c.png)

![Schermafbeelding 2023-03-15 om 21 06 32](https://user-images.githubusercontent.com/89298385/225431319-1d9e4539-8809-4f09-ab0b-4cc3b3c0b190.png)
