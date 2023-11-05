### Installatie🔧

We werken gezamenlijk aan Roelie's repository. Amber heeft Svelte en Prismic geïnstalleerd, dus zijn we begonnen met een goede basis. Van daaruit heeft iedereen in zijn eigen branch gewerkt.

## Amber en Nanzeen🔧
### Amber
Tijdens de bouwfase ben ik eigenlijk vooral bezig geweest met het database in Prismic.io opzetten en de data ophalen uit Prismic.io. Ik wilde heel graag meer leren over Prismic.io omdat ik hier voornamelijk moeite mee had tijdens het bouwen van mijn visitekaartje. 

Ik heb een custom type aangemaakt genaamd 'member' waarin ik alle data komt te staan van elke student. Ik heb vervolgens deze fields toegevoegd omdat we dat willen laten zien op onze squad-page: 

Ik heb de custom types ook een content relationship gegeven zodat dit op de page type getoond kan worden.
![image](https://github.com/r20222/your-tribe-for-life-squad-page/assets/112861033/23b48433-e09b-4632-9a7f-23635869cea8)

Vervolgens heb ik een page type aangemaakt genaamd 'home' en 'squad_b'. De 'home' is voor de login pagina waar alleen ons 6 wordt laten zien, en de 'squad_b' pagina is voor de gallery waar de gehele Squad-B wordt laten zien. Zie als volgt:

Ik heb gekozen voor een single type omdat we deze twee page types, maar 1x gaan gebruiken.
![image](https://github.com/r20222/your-tribe-for-life-squad-page/assets/112861033/df202a1d-99e5-4ac9-95e2-475add312cd2)

In de database zelf heb ik dus een member aan kunnen maken waarin ik alle velden in heb kunnen vullen:

Ik heb elke member een uniek UID gegeven waar ik ook de juiste data heb ingevuld die we dan op de squadpage kunnen vertonen
![image](https://github.com/r20222/your-tribe-for-life-squad-page/assets/112861033/5de7356b-c5d0-41e6-a2ac-6e229913d2f9)
![image](https://github.com/r20222/your-tribe-for-life-squad-page/assets/112861033/440ffeb5-5024-42fb-8e82-8a79d34e27bc)

Door gebruik te maken van slices en die ook een UID te geven, heb ik members kunnen toevoegen aan de home en aan squad-b
![image](https://github.com/r20222/your-tribe-for-life-squad-page/assets/112861033/6b9b2bf0-e84e-4d7d-99ce-3176e92c416f)

![image](https://github.com/r20222/your-tribe-for-life-squad-page/assets/112861033/29a1b473-c6b6-448c-bd7a-6a33fc7eed45)

Uiteindelijk heb ik met code de data kunnen ophalen uit de database van Prismic.io:

Wat er gebeurd in de code is dat een lijst wordt weergegeven waarbij elke item informatie bevat over een member uit squad-b. Voor elk item wordt een hyperlink gemaakt naar een detailpagina met een UID voor dat specifieke lid. Als er een profielfoto beschikbaar is wat wordt gecontroleerd met {#if item.squad_b.data.picture}, wordt deze weergegeven met de opgegeven breedte en hoogte.
```svelte
<section class="squad">
	{#each data.slices[0].items as item}
		<a href="/gallery/{item.squad_b.uid}">
			<article class="profile">
				{#if item.squad_b.data.picture}
					<img
						src={item.squad_b.data.picture.url}
						alt="Profile picture of Squad B"
						width="200"
						height="200"
					/>
				{/if}

				<h1 class="name">{item.squad_b.data.name}</h1>
			</article>
		</a>
	{/each}
</section>
```

### Nazneen

## Daan🔧

Ik heb onder andere gebruik gemaakt van de view transition API die in de les van Joost is voorgekomen. Ik heb voor deze pagina nog de standaard animatie gebruikt van de API maar toch laat ik hier nog even zien hoe ik dit heb gebruikt. Hieronder staat de javascript code die ik hier heb gebruikt om de API toe te kunnen passen, wat hier gebeurd is dat elke keer als er een pagina word ingeladen dat de ViewTransition word afgespeeld.

```js
    import { onNavigate } from '$app/navigation'

    onNavigate((navigation) => {
    if (!document.startViewTransition) return

    return new Promise((resolve) => {
        document.startViewTransition(async () => {
            resolve()
            await navigation.complete
        })
    })
	})
```

## Rick🔧

### Dynamic routing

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

### Roelie helpen met dynamic routing

Toen ik klaar was met een groot gedeelte van mijn taak/pagina ben ik Zenit en Roelie gaan helpen met issues waar hun tegen aanliepen. Zo heb ik roelie bijvoorbeeld geholpen door ook bij haar een dynamische route / '[slug]' map aan te maken aangezien de gallery moest doorlinken naar een persoonlijke pagina van de studenten. Aangezien ik al wist hoe dit moest heb ik haar hier vrij snel mee kunnen helpen. 

### Zenit en Nazneen helpen met overzetten van project en responsive design

Daarnaast had ik Zenit geholpen om haar code vanuit haar eigen code mapje over te zetten naar ons project omdat ze daar een aantal problemen mee had zoals de images in static zetten etc. Ook heb ik Nazneen een klein beetje geholpen door haar pagina (gallery) responsive te maken aangezien zij daar geen tijd meer voor had.

## Roelie🔧

[Bouwen Roelie](https://github.com/r20222/your-tribe-for-life-squad-page/wiki/Roelie's-Dev-Lifecycle#bouwen)

## Zenit🔧
Ik heb de startpagina en de login pagina gemaakt.

Op de startpagina zie je het PlayStation-logo. Als je erop klikt, word je doorgestuurd naar de inlogpagina. Daar kun je een van ons kiezen en vervolgens word je weer terugverwezen naar de startpagina.

```html
  <!-- Iteratie over items in 'slice' -->
  {#each slice.items as item}
	<a href="/home">
	  <!-- Persoon-container -->
	  <div class="person">
		<!-- Profielfoto -->
		<div style="background-image: url('{item.member.data.picture.url}');" class="circle"></div>
		<!-- Naam van de persoon -->
		<h1>{item.member.data.name}</h1>
	  </div>
	</a>
  {/each}
```

Deze code, die ik heb gemaakt, toont een dynamische lijst met personen op een webpagina. Elk persoon wordt weergegeven met een profielfoto en een naam, en je kunt op elk van hen klikken om naar de "/home"-pagina te gaan. De inhoud van de profielfoto en de naam wordt automatisch gegenereerd op basis van de gegevens in slice.items. In essentie is dit een handige manier om een lijst met personen weer te geven en gemakkelijk gegevens toe te voegen of bij te werken zonder de code te hoeven wijzigen.

```html
<SliceZone slices={data.slices} {components} />
```
Deze code maakt het mogelijk om dynamische inhoud op mijn webpagina weer te geven, en ik kan de weergave van die inhoud beheren met behulp van het components-object.