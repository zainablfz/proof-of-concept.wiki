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
## POST Route maken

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


# Basic HTML & CSS

# Brew a potion | POST-route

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

Ik heb ook met `@supports` de scrollbar hidden gemaakt, indien de browser dit support. 
``` CSS
@supports (scrollbar-width: none) {
  form {
    scrollbar-width: none;
  }
}
```

## Laag 3 (usable) | Toast Animation



## Drag-and-drop

# Accessibility

# Performance