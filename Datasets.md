Voor dit project heb ik twee datasets gebruikt. 1 dataset om het cleanen te begrijpen waar er een survey onder de studenten van de tech track een aantal vragen beantwoordden. Deze data moest ik vervolgens door middel van code cleanen. Op het moment dat ik dit schrijf heb ik alleen dat ik de tekst allemaal lowercase kan maken. Als ik meer tijd had, was dat mijn prioriteit geweest.

Voor mijn API "dataset" heb ik gebruik gemaakt van de [PokeAPI](https://pokeapi.co/?ref=apilist.fun). Hierbij heb ik de data opgehaald uit de API en vervolgens gefilterd. Ook heb ik sommige data nog aangepast.

## Data ophalen
Data heb ik via de volgende code opgehaald:
```js
// Survey:
fetch("./dataset_raw.json")
    .then(function (response) {
        // The JSON data will arrive here
        return response.json();
    })
// API:
fetch("https://pokeapi.co/api/v2/pokemon?limit=9&offset=0")
   .then(response => response.json())
```