# Analyseren

Bij het analyseren van de opdracht hebben we eerst een teamcanvas ingevuld. Hierdoor hadden we een beetje een idee van wat iedereen kon en wilde bereiken. Ook hadden we hierin afspraken met elkaar gemaakt.

### Takenverdeling

We hadden Nadat we ontwerpen hadden gemaakt afgesproken met elkaar wie welke pagina zou gaan maken. Ik heb toen de persoonlijke pagina als taak gekregen.

# Ontwerpen

Voor het ontwerpen hadden we een gezamenlijke Figma aangemaakt. Hierin konden we in realtime met elkaar ontwerpen. We hadden als groep het idee om ons ontwerp te inspireren door de layout van playstation. Bekijk hieronder ontwerpen die ik heb gemaakt:

## Mobiele ontwerpen login pagina

De onderstaande ontwerpen zijn mijn eerste ontwerpen voor de eerste pagina met FDND kleuren:

![image](https://github.com/r20222/your-tribe-for-life-squad-page/assets/101579892/6d6eb664-9492-43e8-943b-689ef5293593)

## Mobiele homepagina

Na de login pagina kom je dan op de homepagina met de keuze om op de squadpagemakers te klikken of op een squad.

![image](https://github.com/r20222/your-tribe-for-life-squad-page/assets/101579892/2e971bb1-3964-4785-9a52-80c3ee9134dc)

## Mobiele persoonlijke pagina

Als je op een persoon hebt gedrukt kom je op de persoonlijke pagina.

![image](https://github.com/r20222/your-tribe-for-life-squad-page/assets/101579892/8f3acdfc-9f07-4df5-a1f6-9c6978f80515)


## Mobiele gallery pagina

Als je op een squad had gedrukt kom je op de gallery pagina.

![image](https://github.com/r20222/your-tribe-for-life-squad-page/assets/101579892/14023ed8-dbd0-4701-be15-5157f2beb36d)


## Mobiele ontwerpen met playstation kleuren

We waren niet echt fan van de ontwerpen met FDND kleuren dus heb ik de kleuren aangepast naar kleuren die meer overeenkwamen met de playstation.

![image](https://github.com/r20222/your-tribe-for-life-squad-page/assets/101579892/82f9d983-19b0-4509-aa95-a14241c0421d)


## Persoonlijke pagina ontwerpen

Ik kreeg als taak om de persoonlijke pagina te gaan bouwen. We waren nog niet helemaal tevreden over mijn ontwerpen voor de persoonlijke pagina, dus daarom had ik nog een ontwerp gemaakt in figma.
 
### Definitieve persoonlijke pagina mobiel ontwerp

![image](https://github.com/r20222/your-tribe-for-life-squad-page/assets/101579892/6ef945f3-62c0-43ca-ad78-564b71799c1c)


### Definitieve persoonlijke pagina desktop ontwerp

![image](https://github.com/r20222/your-tribe-for-life-squad-page/assets/101579892/bd51ee28-a87e-4a1b-b84b-9be8661fa429)



# Bouwen

Ik had de opdracht geforkt en had alle teamleden toegevoegd als collaborators. Het leek mij handig om met branches te werken en had voor iedereen een branch aangemaakt.

Ik moet nog best wel wennen aan het werken met Svelte maar ben daar gaandeweg wel al beter in geworden. Om te beginnen heb ik in de routes een mapje genaamd personal-page aangemaakt. Hierin maakte ik het bestand '+page.svelte', hierin kon ik de persoonlijke pagina gaan maken. Omdat ik nog niet goed wist hoe ik dynamisch de data erin moest krijgen was ik gewoon begonnen met een template te maken.


### Header

Rick had een mooie header gemaakt die ik vervolgens met de volgende code erin kon zetten:

```HTML
<script>
    import Header from '$lib/components/Headerhome.svelte'
</script>

<Header />
```

### :global()

In svelte kan je de :global() selector gebruiken. Ik heb dit gebruikt om de html en body aan te spreken omdat er in mijn lokale bestand geen html of body tags stonden.

```HTML
   :global(html){
        background-color: #1F1F1F;
        color:white;
        overflow-x: hidden;
        font-family: 'Open Sans';
        background: url('/bg-home.jpg');
        background-size: cover;
        background-repeat: no-repeat;
    }
    :global(body){
        margin:0rem;
        padding:0rem; 
    }
```

# Integren
# Testen