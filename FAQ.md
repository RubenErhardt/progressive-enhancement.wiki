## Analyse

Een FAQ staat voor "Frequently Asked Questions" (Veelgestelde Vragen). Het is een sectie op een website of in een app die bedoeld is om veelvoorkomende vragen van gebruikers te beantwoorden en om hen te helpen bij het vinden van informatie zonder dat ze contact hoeven op te nemen met de klantenservice of ondersteuning. De core functionaliteit is dus het laten zien van antwoorden op veelgestelde vragen die mensen hebben.

In de demovideo wordt gebruik gemaakt van details en summary, die ga ik ook gebruiken om zo een soort basic FAQ te maken waar je alleen HTML voor nodig hebt. Geen CSS of JS komt hier aan te pas. Deze zal dan ook altijd werken (op de meeste browsers) 
Hier kan je zien dat veel browsers dit supporten daarom gaan we dit ook gebruiken.
![Screenshot 2024-04-01 140119](https://github.com/RubenErhardt/progressive-enhancement/assets/144007147/0d09335d-977f-4777-8f9c-bb51b4502d74)

## Ontwerpen
### Breakdownschets FAQ
![IMG_6500](https://github.com/RubenErhardt/progressive-enhancement/assets/144007147/b9f5ecaa-1f7f-40e5-ad11-db5f6d1cb679)

## Bouwen
### Laag 1 
Nu ik de breakdownschets heb gemaakt, kunnen we heel gemakkelijk deze code in HTML maken.

```HTML
<body>
		<h1>Veelgestelde vragen</h1>
		<details>
			<summary>
				Wat is frontend development?
			</summary>
			<p>
				Een frontend developer ontwerpt en bouwt websites in HTML, CSS en JavaScript. Deze frontend talen leer je bij
				ons, je hebt dus geen voorkennis nodig
			</p>
		</details>
		
		<details>
			<summary>
				Moet ik al kunnen coderen?
			</summary>
			<p>
				Nee, je hebt helemaal geen voorkennis nodig om te beginnen aan deze opleiding, we kunnen je alles leren! Als je
				wel al voorkennis hebt, is dat alleen maar goed, dan kunnen we je helpen je skills te verbeteren en te verdiepen
				in de stof.
			</p>
		</details>
		
		<details>
			<summary>
				Wat is een Associate Degree?
			</summary>
			<p>
				Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5. Een Ad slaat een brug tussen het
				mbo-4 (niveau 4) en een hbo-bachelor (niveau 6). Met een Associate degree kies je voor een praktijkgerichte
				hbo-opleiding; je wordt opgeleid voor een beroep dat aansluit bij de praktijk. In dit geval word je opgeleid tot
				‘frontend designer/developer' of kortweg ‘frontender’. Frontenders ontwerpen en maken interactieve,
				toegankelijke toepassingen voor het web. Frontenders werken binnen het gebied van software development,
				interactieontwerp en digitaal visueel ontwerp.
				Na afronding van deze tweejarige hbo-opleiding, krijg je een wettelijk erkend hbo-diploma met de graad Associate
				degree. Met dit Ad-diploma kun je direct aan de slag in het werkveld of doorstromen naar de bacheloropleiding
				Communication and Multimedia Design (CMD).
			</p>
		</details>
	</body>
```

### Laag 2
Laten we nu CSS gaan toevoegen en kijken of de verschillende browsers dit nog toestaan zonder dingen weg te laten.
```HTML
details {
				margin-bottom: 2em;
				margin-top: 1em;
			}

			summary {
				font-weight: bold;
   				cursor: pointer;
    			outline: 2px solid black; 
    			padding: 15px 10px; 
				padding-left: 30px;
    			border-radius: 8px; 
    			color: black;
				width: 250px;
				list-style: none;
				position: relative;
			}

			p{
				margin-left: 20px;
			}


summary::before {
	content: '+'; 
    position: absolute; 
    left: 0; 
    top: 0; 
    margin-top: 8px;
	margin-left: 10px;
	font-size: 1.5em;
}

details[open] summary::before {
    content: '\2715'; 
	font-size: 1em;
	margin-top: 15px;
}

.Vraag-1[open] summary {
	outline: none;
}

.Vraag-1[open]{
	background-color: #a675f5;
	border-radius: 10px;
	margin-left: 5px;
}

.Vraag-2[open] summary {
	outline: none;
}

.Vraag-2[open]{
	background-color: #66e5bf;
	border-radius: 10px;
	margin-left: 5px;
}

.Vraag-3[open] summary {
	outline: none;
}

.Vraag-3[open]{
	background-color:#fffc86;
	border-radius: 10px;
	margin-left: 5px;
}

		</style>
	</head>
	<body>
		<h1>Veelgestelde vragen</h1>
		<details class="Vraag-1">
			<summary>
				Wat is frontend development?
			</summary>
			<p>
				Een frontend developer ontwerpt en bouwt websites in HTML, CSS en JavaScript. Deze frontend talen leer je bij
				ons, je hebt dus geen voorkennis nodig
			</p>
		</details>
		
		<details class="Vraag-2">
			<summary>
				Moet ik al kunnen coderen?
			</summary>
			<p>
				Nee, je hebt helemaal geen voorkennis nodig om te beginnen aan deze opleiding, we kunnen je alles leren! Als je
				wel al voorkennis hebt, is dat alleen maar goed, dan kunnen we je helpen je skills te verbeteren en te verdiepen
				in de stof.
			</p>
		</details>
		
		<details class="Vraag-3">
			<summary>
				Wat is een Associate Degree?
			</summary>
			<p>
				Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5. Een Ad slaat een brug tussen het
				mbo-4 (niveau 4) en een hbo-bachelor (niveau 6). Met een Associate degree kies je voor een praktijkgerichte
				hbo-opleiding; je wordt opgeleid voor een beroep dat aansluit bij de praktijk. In dit geval word je opgeleid tot
				‘frontend designer/developer' of kortweg ‘frontender’. Frontenders ontwerpen en maken interactieve,
				toegankelijke toepassingen voor het web. Frontenders werken binnen het gebied van software development,
				interactieontwerp en digitaal visueel ontwerp.
				Na afronding van deze tweejarige hbo-opleiding, krijg je een wettelijk erkend hbo-diploma met de graad Associate
				degree. Met dit Ad-diploma kun je direct aan de slag in het werkveld of doorstromen naar de bacheloropleiding
				Communication and Multimedia Design (CMD).
			</p>
		</details>
	</body>
```

### Laag 3 
```HTML
details {
    margin-top: 1em;
}

summary {
    font-weight: bold;
    cursor: pointer;
    outline: 2px solid black;
    padding: 15px 10px;
    padding-left: 30px;
    border-radius: 8px; /* Border-radius alleen toepassen op summary */
    color: black;
    width: 250px;
    list-style: none;
    position: relative;
    background-color: #fff; /* Standaard achtergrondkleur van de samenvatting */
}

p {
    font-weight: bold;
	border-radius: 8px;
	padding: 20px 20px 20px 20px;
    margin: 0; /* Voeg dit toe om de standaardmarges van het p-element te verwijderen */
}

summary::before {
    content: '+';
    position: absolute;
    left: 0;
    top: 0;
    margin-top: 8px;
    margin-left: 10px;
    font-size: 1.5em;
}

details[open] summary::before {
    content: '\2715';
    font-size: 1em;
    margin-top: 15px;
}

.Vraag-1[open] summary,
.Vraag-1[open] p {
    background-color: #a675f5; /* Achtergrondkleur voor Vraag 1 */
    outline: none;
    position: relative; /* Zorg ervoor dat pseudo-element relatief is aan de samenvatting */
    z-index: 1; /* Zet samenvatting bovenop pseudo-element */
    max-width: 500px; /* Geef afgeronde hoeken aan */
    margin: 0; /* Voeg dit toe om de standaardmarges van het p-element te verwijderen */
}

.Vraag-2[open] summary,
.Vraag-2[open] p {
    background-color: #66e5bf; /* Achtergrondkleur voor Vraag 2 */
    max-width: 500px;
    outline: none;
    margin: 0; /* Voeg dit toe om de standaardmarges van het p-element te verwijderen */
}

.Vraag-3[open] summary,
.Vraag-3[open] p {
    background-color: #fffc86; /* Achtergrondkleur voor Vraag 3 */
    outline: none;
    max-width: 500px; /* Geef afgeronde hoeken aan */
    margin: 0; /* Voeg dit toe om de standaardmarges van het p-element te verwijderen */
    margin-left: 5px; /* Voeg een beetje marge toe aan de linkerkant */
}

details[open] summary {
    border-bottom-right-radius: 0; /* Verwijder de border-radius aan de onderkant wanneer geopend */
    border-bottom-left-radius: 0; /* Verwijder de border-radius aan de onderkant wanneer geopend */
}

details[open] p {
    border-top-right-radius: 0; /* Verwijder de border-radius aan de onderkant wanneer geopend */
    border-top-left-radius: 0; /* Verwijder de border-radius aan de onderkant wanneer geopend */
}
```


## Testen
### Test Laag 1 
Laten we nu in verschillende browsers deze HTML testen. Ik ga dit testen in chrome, firefox en internet explorer.
[Test Laag 1 ](https://github.com/RubenErhardt/progressive-enhancement/assets/144007147/02fc3280-b5ee-405c-be00-863f59633fdf)

### Test Laag 2 
Werkt top in alle 3 de browsers weer, hier is een filmpje: 
https://github.com/RubenErhardt/progressive-enhancement/assets/144007147/3953cdc2-4aa5-48fc-bf82-f317982363f3

### Test Laag 3
Alles werkt naar behoren op verschillende browsers, ik heb ook alleen maar HTML en CSS gebruikt waardoor er weinig problemen zullen zijn.





