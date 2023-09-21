### Installatie🔧

We werken gezamenlijk aan Roelie's repository. Amber heeft Svelte en Prismic geïnstalleerd, dus zijn we begonnen met een goede basis. Van daaruit heeft iedereen in zijn eigen branch gewerkt.

## Amber en Nanzeen🔧

## Daan🔧

## Rick🔧

Ik ben in de bouwfase vooral bezig geweest met het maken van de homepagina, op de homepagina moest ons groepje komen te staan waarop je dan vervolgens kon klikken om hun informatie te zien. Ik had dit eerst gedaan doormiddel van JS een 'activeIndex ' mee te geven en op basis daarvan de juiste content te laten zien, maar door feedback van Krijn over progressive enchancement wou ik eigenlijk al snel dat weghalen en een eigen pagina voor elke member maken. Ik heb dit uiteindelijk kunnen regelen door een dynamic route te maken met een '[slug]' map waardoor eigenlijk elke member dezelfde '+page.svelte' pagina gebruikte en ik niet 6x dezelfde map hoefte te kopieeren.

![mapstructuur](https://github.com/r20222/your-tribe-for-life-squad-page/assets/112856287/52c34e4b-ac22-4026-bbc2-0f1bc6836530)

### +page.server.js code
```js
import { createClient } from '$lib/prismicio';

export async function load({ params }) {
  const { slug } = params; // Haal de slug op uit de URL

  const client = createClient(); // Pas eventueel de clientconfiguratie aan zoals nodig

  // Haal de gegevens van de specifieke "member" op basis van de slug
  const document = await client.getByUID('member', slug);

  if (!document) {
    // Als er geen overeenkomende "member" is gevonden, kun je een foutafhandeling doen
    return {
      status: 404,
      error: 'Member not found',
    };
  }

  return document.data
}
```

### Teamgenoten geholpen

Toen ik klaar was met een groot gedeelte van mijn taak/pagina ben ik Zenit en Roelie gaan helpen met issues waar hun tegen aanliepen. Zo heb ik roelie bijvoorbeeld geholpen door ook bij haar een dynamische route / '[slug]' map aan te maken aangezien de gallery moest doorlinken naar een persoonlijke pagina van de studenten. Aangezien ik al wist hoe dit moest heb ik haar hier vrij snel mee kunnen helpen. 

Daarnaast had ik Zenit geholpen om haar code vanuit haar eigen code mapje over te zetten naar ons project omdat ze daar een aantal problemen mee had zoals de images in static zetten etc. 

## Roelie🔧

## Zenit🔧