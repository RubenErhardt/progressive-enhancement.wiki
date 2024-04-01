## Analyse 
Het "rating component" is een onderdeel van een website of app waarmee gebruikers items kunnen beoordelen, zoals producten, films, restaurants, enzovoort. De core functionaliteit ervan is het verzamelen en weergeven van gebruikersbeoordelingen, waardoor andere gebruikers kunnen zien wat mensen van een bepaald item vinden voordat ze het zelf proberen of kopen.

Ik ga gebruik maken van SVG's 
![Screenshot 2024-04-01 155835](https://github.com/RubenErhardt/progressive-enhancement/assets/144007147/030bf0b3-0cc8-4382-a1a0-8f78517e3dca)


## Ontwerpen

## Bouwen
### Laag 1 
```HTML

.star{
	cursor: pointer;
	width: 100px;
}

.star:hover path {
  fill: #66E5BF;
}
</style>
		<h1>Rating</h1>
		<form method="post" class="rating-form">
			<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" class="star">
			  <path fill="none" stroke="#66E5BF" stroke-width="2" d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798z"></path>
			</svg>
			<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" class="star">
			  <path fill="none" stroke="#66E5BF" stroke-width="2" d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798z"></path>
			</svg>
			<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" class="star">
			  <path fill="none" stroke="#66E5BF" stroke-width="2" d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798z"></path>
			</svg>
			<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" class="star">
			  <path fill="none" stroke="#66E5BF" stroke-width="2" d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798z"></path>
			</svg>
			<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" class="star">
			  <path fill="none" stroke="#66E5BF" stroke-width="2" d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798z"></path>
			</svg>
			</form>
	</body>
```

## Testen
### Laag 1
https://github.com/RubenErhardt/progressive-enhancement/assets/144007147/1787863e-3ada-41d5-b6c8-e1f23f8ee814
