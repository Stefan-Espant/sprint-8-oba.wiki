## Analyseren

Voor het analyseren heb ik een debriefing opgemaakt. Daarnaast hadden we met de opdrachtgever een Miro ingevuld. 
Hierin hadden we verschillende stukken layout in geplaatst die interessant waren voor het ontwerp.

[Ga naar het miro bord](https://miro.com/app/board/uXjVPhXSEp0=/)

<img width="1440" alt="Schermafbeelding 2023-03-15 om 11 54 02" src="https://user-images.githubusercontent.com/89298385/225288211-c79fa83a-402a-4363-9237-3c6a3b51c90b.png">

## Ontwerpen

Ook heb ik naast diverse schetsen een mobiel figma ontwerp gebouwd.  
[Figma mobiel ontwerp](https://www.figma.com/file/CqzWrwT7Gr8DsulpTsSZas/oba-mobiel-ontwerp?node-id=0%3A1&t=9TmFERxkYwxuJaEy-1)

## Bouwen

Voor het bouwen heb ik twee pagina's gebouwd voor de overzichtspagina en de detailpagina. 
De overzichtspagina laad de boeken in op de volgende manier:

```ejs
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


## Integreren

## Testen
