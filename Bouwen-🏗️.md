#Bouwen

## Het project opzetten


Ons project begon met het opzetten van de ontwikkelingsomgeving. We creëerden een nieuw Svelte-project in de huidige directory met het volgende commando:

```bash
npm create svelte@latest
```

Vervolgens hebben we alle benodigde afhankelijkheden geïnstalleerd met:

```bash
npm install
```

En om de ontwikkelingsserver te starten, voerden we dit uit:

```bash
npm run dev
```

Na het opzetten van de basisstructuur, was het tijd om Slicemachine te integreren. We deden dit met het volgende commando:

```bash
npx @slicemachine/init@latest
```

Aangezien we van plan waren Prismic als ons CMS te gebruiken, hebben we Slicemachine gekoppeld aan onze Prismic-repositories. Dit vereiste dat we de gegenereerde code aan de terminal toevoegden, waardoor we toegang kregen tot onze CMS-omgeving.

Daarna begonnen we met het definiëren van onze gegevensmodellen. We maakten eerst een paginatype 'Home' in de Page types met de volgende velden:

```javascript
{
  uid: "string",
  title: "string",
  intro_text: "richtext"
}
```

Deze velden waren essentieel voor het opstellen van de homepagina. De rest van de inhoud zou afkomstig zijn van onze aangepaste typen.

Vervolgens hebben we twee aangepaste typen gedefinieerd: 'members' en 'horoscope info'. Hier zijn de velden die we voor 'members' hebben toegevoegd:

En voor 'horoscope info' hebben we deze velden gedefinieerd
Het uitdagende deel was om deze gegevens dynamisch in de homepagina te integreren. Hiervoor hebben we binnen de Page types een 'slice zone' toegevoegd:

En daarin hebben we een herhaalbare zone 'content relationship' gemaakt om verbindingen te maken met onze aangepaste typen. Hierdoor konden we de benodigde gegevens dynamisch en flexibel in de homepagina opnemen.

Met deze configuratie konden we onze website ontwikkelen met Svelte, SvelteKit en Prismic, en de inhoud beheren met Slicemachine. Dit stelde ons in staat om een krachtige website te bouwen die eenvoudig te onderhouden en uit te breiden was.

Nadat we de gegevensmodellen hadden opgezet, gingen we verder met het schrijven van de code.

Binnen de map van de homepagina ('src/routes/home') hebben we een bestand met de naam '+page.svelte' aangemaakt. Dit bestand was voornamelijk bedoeld voor het definiëren van onze HTML-structuur, CSS-styling en JavaScript-logica voor de clientzijde van de website.

Echter, om server-side JavaScript code te schrijven en de gegevens van Slicemachine en Prismic op te halen, moesten we een apart bestand genaamd '+page.server.js' aanmaken. Hier hebben we een stuk code geschreven dat er ongeveer als volgt uitzag:

```javascript
import { createClient } from '@prismicio/client';

export async function load({ fetch, request }) {
  const client = createClient({ fetch, request });

  const document = await client.getByUID('home', 'home', {
    'fetchLinks': [
      'squadmembers.name',
      'squadmembers.horoscope',
      'squadmembers.age',
      'squadmembers.memberimage',
      'squadmembers.horoscopeimage',
      'squadmembers.favoritecodelanguage',
      'squadmembers.squad',
      'squadmembers.profielcardlink',
      'horoscoperad.uid',
      'horoscoperad.title',
      'horoscoperad.zodiacicon',
      'horoscoperad.explanationtext',
      'horoscoperad.horoscopecard'
    ]
  });
  
  return document.data;
}
```

In dit stuk code hebben we de Prismic API-client geïmporteerd en een functie 'load' gedefinieerd die wordt gebruikt om gegevens op te halen vanuit Prismic. We hebben specifieke velden gespecificeerd die we nodig hadden voor onze homepagina en horoscopen.

Dit stelde ons in staat om dynamische gegevens van Prismic te halen en deze te integreren in de HTML-structuur die we hadden gedefinieerd in '+page.svelte'. Op deze manier konden we een flexibele en gegevensgestuurde website ontwikkelen met behulp van Svelte, SvelteKit, Slicemachine en Prismic.

In de 'src/lib' map hebben we een speciale map genaamd 'slices' aangemaakt om de opmaak van onze data verder te definiëren en te verfijnen. Binnen deze map hebben we een bestand genaamd 'index.svelte' gemaakt, waarin we de gegevens van Slicemachine hebben aangeroepen en geïntegreerd in de pagina.

In dit 'index.svelte' bestand gebruikten we een 'each'-lus om door de items in de slice te itereren. Hier is een deel van de code:

```html
{#each slice.items as item, index}
  <h2>{item.squadmembers.data.name[0].text}</h2>
  <div class="top-card-img">
    <img
      src={item.squadmembers.data.memberimage.url}
      alt={item.squadmembers.data.name[0].text}
    />
  </div>
{/each}
```

Met deze code haalden we de naam van elk squadlid op uit de gegevens en plaatsten deze in een `<h2>`-element. Ook hebben we de afbeelding van elk squadlid opgehaald en deze weergegeven met een `<img>`-element.

Dit stelde ons in staat om de dynamische gegevens van Prismic op een gestructureerde manier in onze website op te nemen. Met Svelte's templating en componenten konden we de data op een intuïtieve manier weergeven en de pagina dynamisch genereren op basis van de inhoud die we hadden gedefinieerd in Slicemachine en Prismic.

## Het flippen van de kaartjes

Mijn zelfgevonden materie is [een code voorbeeld](https://codesandbox.io/s/css-flip3d-card-with-two-images-svelte-2gl9c?file=/App.svelte) waarbij er 1 kaartje om wordt geflipt met Svelte. Ik heb dit eerst in [de code](https://github.com/Maaike0904/your-tribe-for-life-squad-page/commit/8fb4d7c4b43f9dd3ee6affa77adfbd57b959ba00) geplaatst. 


De code werkt doordat de kaartjes een class met flipped hebben meegekregen. De onclick functie is hierbij inline geschreven.
```js
 <main class:flipped on:click="{() => flipped = !flipped}">
```
Deze class is ook een variabel en staat nu standaard op false, met een onclick wordt de status veranderd naar true waarbij de class flipped wordt geactiveerd. In de class flipped wordt gezegd dat het kaartje 180 graden moet draaien.

```js
 let flipped = false
```

Toen ik de code op de juiste manier om de for each loop voor de members had gezet, draaide alle member tegelijk. Ik kwam erachter dat ze allemaal tegelijk draaide omdat het om de hele loop heen stond. Vervolgens heb ik in javascript ook een for each loop geschreven voor het draaien van ieder kaartje. Dat heb ik gedaan door een array aan te maken, en een functie die de status van de kaartjes toggled naar true of false. 

```js
//Dit is de nieuwe array

let flippedStates = new Array(slice.items.length).fill(false);

// met hieronder de nieuwe functie

function toggleCard(index) {
    flippedStates[index] = !flippedStates[index];
  }

```
Vervolgens heb ik ook de code voor de main aan moeten passen zodat de kaartjes "opzoek" gaan naar de togglecard functie.

```js
<main class:flipped={flippedStates[index]} on:click={() => toggleCard(index)}>
```



## Bronnen

https://codesandbox.io/s/css-flip3d-card-with-two-images-svelte-2gl9c?file=/App.svelte