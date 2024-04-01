## Analyse 
Het "rating component" is een onderdeel van een website of app waarmee gebruikers items kunnen beoordelen, zoals producten, films, restaurants, enzovoort. De core functionaliteit ervan is het verzamelen en weergeven van gebruikersbeoordelingen, waardoor andere gebruikers kunnen zien wat mensen van een bepaald item vinden voordat ze het zelf proberen of kopen.

Ik ga gebruik maken van SVG's 
![Screenshot 2024-04-01 155835](https://github.com/RubenErhardt/progressive-enhancement/assets/144007147/030bf0b3-0cc8-4382-a1a0-8f78517e3dca)

Ik kan ook gebruik maken van checkbox en labels, deze zijn goed te gebruiken in verschillende browsers. 
![Screenshot 2024-04-01 171828](https://github.com/RubenErhardt/progressive-enhancement/assets/144007147/e5b1ab39-f922-4ae1-af05-f8d486ddfb2e)
![Screenshot 2024-04-01 171751](https://github.com/RubenErhardt/progressive-enhancement/assets/144007147/dc340e72-2a32-490c-8640-1cc4a45c4047)

## Ontwerpen
### Breakdownschets Rating
![IMG_6503](https://github.com/RubenErhardt/progressive-enhancement/assets/144007147/95288f7c-c04a-419f-b164-2283610ebc59)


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

### Laag 2 
Je kan de sterren ook zien als een soort checkbox. Dan krijg je dit effect 
```HTML
<!DOCTYPE html>
<html>
<head>
    <style>
        .star {
            cursor: pointer;
            width: 100px;
            display: none; /* Verbergt de checkboxes */
        }

        .star + label {
            display: inline-block;
            width: 32px;
            height: 32px;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" fill="none" stroke="%2366E5BF" stroke-width="2"><path d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798z"/></svg>');
            background-repeat: no-repeat;
            background-size: cover;
            margin-right: 5px;
        }

        .star:checked + label {
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" fill="%2366E5BF"><path d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798z"/></svg>');
        }

        .star:hover + label,
        .star:checked:hover + label {
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" fill="%2366E5BF"><path d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798z"/></svg>');
        }
    </style>
</head>
<body>
    <h1>Rating</h1>
    <form method="post">
        <input type="checkbox" class="star" id="star1">
        <label for="star1"></label>

        <input type="checkbox" class="star" id="star2">
        <label for="star2"></label>

        <input type="checkbox" class="star" id="star3">
        <label for="star3"></label>

        <input type="checkbox" class="star" id="star4">
        <label for="star4"></label>

        <input type="checkbox" class="star" id="star5">
        <label for="star5"></label>
    </form>
</body>
</html>
```

### Laag 3
We kunnen hier javascript bij toevoegen zodat het beter werkt
```
<!DOCTYPE html>
<html>
<head>
    <style>
        .star {
            cursor: pointer;
            width: 100px;
            display: none;
        }

        .star + label {
            display: inline-block;
            width: 32px;
            height: 32px;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" fill="none" stroke="%2366E5BF" stroke-width="2"><path d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798z"/></svg>');
            background-repeat: no-repeat;
            background-size: cover;
            margin-right: 5px;
        }

        .star:checked + label {
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" fill="%2366E5BF"><path d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798z"/></svg>');
        }

        .star:hover + label {
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" fill="%2366E5BF"><path d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798z"/></svg>');
        }
    </style>
</head>
<body>
    <h1>Rating</h1>
    <form method="post">
        <input type="checkbox" class="star" id="star1" onclick="fillStars(1)">
        <label for="star1"></label>

        <input type="checkbox" class="star" id="star2" onclick="fillStars(2)">
        <label for="star2"></label>

        <input type="checkbox" class="star" id="star3" onclick="fillStars(3)">
        <label for="star3"></label>

        <input type="checkbox" class="star" id="star4" onclick="fillStars(4)">
        <label for="star4"></label>

        <input type="checkbox" class="star" id="star5" onclick="fillStars(5)">
        <label for="star5"></label>
    </form>

    <script>
        function fillStars(starClicked) {
            for (let i = 1; i <= 5; i++) {
                const starCheckbox = document.getElementById(`star${i}`);
                if (i <= starClicked) {
                    starCheckbox.checked = true;
                } else {
                    starCheckbox.checked = false;
                }
            }
        }

        const stars = document.querySelectorAll('.star');
        stars.forEach((star, index) => {
            star.addEventListener('mouseenter', () => {
                fillStars(index + 1);
            });
            star.addEventListener('mouseleave', () => {
                const checkedStar = document.querySelector('.star:checked');
                const checkedIndex = Array.from(stars).indexOf(checkedStar);
                fillStars(checkedIndex + 1);
            });
        });
    </script>
</body>
</html>
```

## Testen

Laten we nu in verschillende browsers deze HTML testen. Ik ga dit testen in chrome, firefox en internet explorer
### Laag 1
https://github.com/RubenErhardt/progressive-enhancement/assets/144007147/1787863e-3ada-41d5-b6c8-e1f23f8ee814

### Laag 2 

https://github.com/RubenErhardt/progressive-enhancement/assets/144007147/3fb9f95d-29c4-49c6-81f3-7ec88b5dc9a7

### Laag 3 
https://github.com/RubenErhardt/progressive-enhancement/assets/144007147/cb580417-812f-46f1-b869-93bf19effda1

Ik heb elke laag individueel in de browser getest, er zijn geen dingen die opvallen alle 3 de lagen werken bij de verschillende browsers.


