# Inrichten ontwikkelomgeving

Om het project klaar te zetten heb ik mappen gekopieerd van oude projecten en `npm install` uitgevoerd in de terminal. 


# Opzetten van de server
Ik ben begonnen met het opzetten van de server, zoals het importeren van alle nodige bestanden, mappen instellen, variabelen definiëren, GET- en POST-routes aanmaken en het aanroepen van een port. 

## Het importeren van mappen en deze instellen

``` JavaScript

// Importeren
import express from "express"
import fetchJson from './helpers/fetch-json.js'
const app = express()

// Mappen instellen
app.set('view engine', 'ejs')
app.set('views', './views')
app.use(express.static('public'))
app.use(express.urlencoded({ extended: true }))

```

## Variabelen definiëren

``` JavaScript
const apiUrl = "https://potion-api-jet.vercel.app/",
      potionsUrl = `${apiUrl}potions`,
      ingredientsUrl = `${apiUrl}ingredients`;
```

## GET Routes aanmaken
Ik heb meerdere GET-routes gemaakt voor de website. 

``` JavaScript
app.get('/', (request, response) => {
  Promise.all([
    fetchJson(`${potionsUrl}`),
    fetchJson(`${ingredientsUrl}`)
  ]).then(([potions, ingredients]) => {


  response.render('index', {potions, ingredients });
  })
})


app.get('/brew', (request, response) => {
  Promise.all([
    fetchJson(`${potionsUrl}`),
    fetchJson(`${ingredientsUrl}`)
  ]).then(([potions, ingredients]) => {


  response.render('brew', {potions, ingredients });
  })
})

app.get('/potions', (request, response) => {
  Promise.all([
    fetchJson(`${potionsUrl}`),
    fetchJson(`${ingredientsUrl}`)
  ]).then(([potions, ingredients]) => {
    response.render('potions', {potions, ingredients });
  })
})


app.get('/potion/:id', (request, response) =>{
  fetchJson(`${potionsUrl}/${request.params.id}`).then((potion) =>{
    response.render('potion', {potion});
  })
})


app.get('/nasty-potion', (request, response) =>{
  response.render('nasty-potion')
})
``` 
## Brew a Potion | POST Route

Ik heb ook een POST-route aangemaakt voor het brewen van een potion, waar het checkt of de ingrediënten een match zijn met de potions

``` JavaScript
// POST-route


app.post('/brew', (request, response) => {
  fetchJson(`${potionsUrl}`).then((potions) => {
    let ingredients = request.body.ingredients;
    let matchFound = false;
    let matchedPotionId = null;


    if (!Array.isArray(ingredients)) {
      return response.status(400).send('You need 2 or more ingredients to brew a potion.');
    }


    ingredients = ingredients.map(Number);


    function sortArray(arr) {
      return arr.map(Number).sort((a, b) => a - b); 
    }


    for (let i = 0; i < potions.length; i++){
      const sortPotionIngredients = sortArray(potions[i].ingredients);
      if (JSON.stringify(ingredients) === JSON.stringify(sortPotionIngredients)){
        matchFound = true;
        matchedPotionId = potions[i].id;
      } 
    }
    
    if (matchFound) {
      response.redirect(301, `/potion/${matchedPotionId}`)
    } else {
      response.redirect(301, '/nasty-potion')
    }
  })
})
```


# Basic CSS

Ik heb voordat ik begon met de styling de `custom properties` ingesteld voor het project. Dit zijn de kleuren en de font-face. 
``` CSS

@font-face {
  font-family: "MedievalSharp";
  src: url("../../assets/fonts/MedievalSharp-Regular.ttf");
}

:root {
  --primary-color-1: #8806d8;
  --secundary-color-2: #ed663c;
  --tertiary-color: #ff8a19;
  --white: #fff;
  --black: #000;
}
```

# Progressive Enhancement 

Voor de brewing potion webgame heb ik zoveel mogelijk gewerkt volgens het principe Progressive Enhancement en heb ik volgens de vier lagen gebouwd. In dit project ligt de focus op het maken van animaties, maar het is natuurlijk ook belangrijk dat het functioneel is. Dit is hoe ik het volgens de 4 lagen heb gebouwd:

Laag 1 (functional): HTML / server-side post
Laag 2 (reliable): Styling met CSS. 
Laag 3 (usable): Een Toast Animation wanneer de gebruiker alleen maar een ingrediënt toevoegt, krijgen zij een melding op dezelfde pagina ipv naar een andere pagina gebracht te worden. 
Laag 4 (pleasurable): Een drag-and-drop functionality zodat de gebruiker een beter gevoel heeft dat hij/zij het in de cauldron zet. 

## Laag 1 (functional) | HTML

Ik ben begonnen met de HTML waarbij er een form is met een `forEach` loop voor elke ingredient. Ik heb hier gekozen voor checkboxes in de form zodat de gebruiker als het ware de checkboxes aanvinkt in de form en een submit doet naar de server. 

``` HTML
<button type="submit" class="button" form="ingredient-list">Start brewing</button>

  <form method="post" action="/brew" id="ingredient-list">
    <% ingredients.forEach(ingredient => { %>
      <div class="ingredients-container" draggable="true" id="ingredient-<%= ingredient.id %>">
        <fieldset>
          <input name="ingredients" type="checkbox" value="<%= ingredient.id %>" id="checkbox-<%= ingredient.id %>">
          <label for="checkbox-<%= ingredient.id %>">
            <img src="<%= ingredient.asset %>" alt="<%= ingredient.name %>" width="80" height="80">
          </label>
        </fieldset>
      </div>
    <% }) %> 
  </form>

```
## Laag 2 (reliable) | CSS

Ik wilde de checkbox niet meer zichtbaar hebben met CSS, want dit vond ik niet zo mooi. Dit heb ik zo gedaan: 

``` CSS
input[type="checkbox"] {
  position: absolute;
  clip: rect(0, 0, 0, 0);
  height: 1px;
  width: 1px;
  margin: -1px;
  padding: 0;
  border: 0;
  overflow: hidden;
}
```

Ik heb in CSS de kleur van de input veranderd wanneer deze `checked` is, zodat de gebruiker feedback krijgt dat er op het ingrediënt geklikt is. 

``` CSS
input:checked ~ label img:nth-child(1) {
 filter: blur(3px) grayscale(80%);
}
```
<img width="554" alt="Scherm­afbeelding 2024-06-21 om 09 52 18" src="https://github.com/zainablfz/proof-of-concept/assets/144009548/1ae8d182-e741-4db4-925c-32629f58c453">

Ik heb ook met `@supports` de scrollbar hidden gemaakt, indien de browser dit support. 
``` CSS
@supports (scrollbar-width: none) {
  form {
    scrollbar-width: none;
  }
}
```

## Laag 3 (usable) | Toast Animation
Na feedback van de tussentijdse meeting heb ik een toast animation gemaakt om de gebruiker feedback te geven dat zij 2 of meer ingrediënten moeten toevoegen om een potion te maken indien zij maar 0/1 hebben aangeklikt. Zo ziet het eruit:
<img width="557" alt="Scherm­afbeelding 2024-06-21 om 09 53 01" src="https://github.com/zainablfz/proof-of-concept/assets/144009548/0b642977-397d-4310-8a5f-e52ceae4fd06">

In de HTML is het alleen een `p` element met een id en een class

``` HTML
<p id="toast" class="toast">You need 2 or more ingredients to brew a potion.</p>
```

In de CSS heb ik er een styling aan gegeven en een animatie voor wanneer het in beeld verschijnt:

``` CSS
.toast.show {
  visibility: visible;
  animation: fadein 0.5s, fadeout 0.5s 2.5s;
}

@keyframes fadein {
  from {
    bottom: 0;
    opacity: 0;
  }
  to {
    bottom: 30px;
    opacity: 1;
  }
}
@keyframes fadeout {
  from {
    bottom: 30px;
    opacity: 1;
  }
  to {
    bottom: 0;
    opacity: 0;
  }
}
```

In de JS ziet het er zo uit, deze code definieert een JavaScript-functie die een tijdelijke berichtvenster toont op een webpagina met een opgegeven tekst. Het bericht blijft 3 seconden zichtbaar en verdwijnt daarna automatisch:

``` JavaScript
  function showToast(message) {
    toast.textContent = message;
    toast.className = 'toast show';
    setTimeout(() => {
      toast.className = 'toast';
    }, 3000);
  }
  form.addEventListener('submit', function(event) {
    event.preventDefault(); 

    const formData = new FormData(form);

    const selectedIngredients = Array.from(formData.getAll('ingredients'));

    if (selectedIngredients.length < 2) {
      showToast('You need 2 or more ingredients to brew a potion.');
      return;
    }

    fetch('/brew', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(Object.fromEntries(formData))
    })
    .then(response => {
      if (!response.ok) {
        return response.text().then(text => { throw new Error(text); });
      }
      return response.json();
    })
    .then(data => {
      console.log('Success:', data);
    })
    .catch(error => {
      console.error('Error:', error);
      if (error.message === 'No matching potion found.') {
        // window.location.href = '/nasty-potion'; 
      } else {
        {
        window.location.href = '/nasty-potion'; // Redirect naar nasty potion pagina
      };
      }
    });
  });
});
```

## Laag 4 (pleasurable laag) | Drag-and-drop

Na feedback te hebben verzameld na de user tests heb ik geconcludeerd dat de gebruikers de ingrediënten wilden slepen naar de cauldron. Als de laatste laag heb ik mij daarom gefocust op het maken van een drag-and-drop functionaliteit. Dit kwam uit de user testen waarbij beide gebruikers de eerste gedachte was om de ingrediënten in de cauldron te slepen. 

In de HTML heb ik de `.ingredients-container` een `draggable=true` gegeven:

```HTML
<div class="ingredients-container" draggable="true"

```

In JavaScript ziet de drag-and-drop event er zo uit:

``` JavaScript
 ingredientsContainers.forEach(container => {
    container.addEventListener('dragstart', function(event) {
      event.dataTransfer.setData('text/plain', container.id);
    });
  });

  cauldron.addEventListener('drop', function(event) {
    event.preventDefault();

    const ingredientId = event.dataTransfer.getData('text/plain');
    const ingredientContainer = document.getElementById(ingredientId);
    const ingredientValue = ingredientId.replace('ingredient-', '');

    console.log('Ingrediënt ID:', ingredientId);

    cauldron.appendChild(ingredientContainer);

    let input = document.createElement('input');
    input.type = 'hidden';
    input.name = 'ingredients';
    input.value = ingredientValue;
    form.appendChild(input);

    console.log('Formulierdata:', new FormData(form));
  });

  cauldron.addEventListener('dragover', function(event) {
    event.preventDefault();
  });
```

# Accessibility
Een van de randvoorwaarden van dit project is dat de interactieve elementen keyboard accessible moeten zijn. 

Dit heb ik zo in CSS gedaan:

``` CSS 
:focus:not(:focus-visible) ~ .ingredient-card {
  visibility: hidden;
  opacity: 0;
}

fieldset:has(:focus-visible) ~ .ingredient-card {
  visibility: visible;
  opacity: 1;
```

Dit zorgt ervoor dat wanneer een element de focus heeft maar de focus niet zichtbaar is (:focus:not(:focus-visible)), worden bijbehorende .ingredient-card elementen verborgen en doorzichtig gemaakt.
En wanneer een fieldset element een kind heeft dat "focus visible" is (fieldset:has(:focus-visible)), worden bijbehorende .ingredient-card elementen zichtbaar en ondoorzichtig gemaakt.


# Performance

## Cumulative Layout Shifts

Ik heb vaste waardes aan de images gegeven om CLS te voorkomen: 

``` HTML
<img src="../../assets/images/cauldron.png" class="cauldron" id="cauldron" alt="cauldron" width="400" height="400">
```

``` HTML
<img src="<%= ingredient.asset %>" alt="<%= ingredient.name %>" width="80" height="80">
```
## Responsive image formats
Ik bied met behulp van het `<picture>` element met daarin verschillende `<source>` verschillende image formats. 

``` HTML
  <picture>
    <source src="../../assets/images/cauldron.avif" type="image/avif">
    <source src="../../assets/images/cauldron.webp" type="image/webp">
    <img src="../../assets/images/cauldron.png" class="cauldron" id="cauldron" alt="cauldron" width="400" height="400">
  </picture>
```