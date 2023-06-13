# Bouwen 

## Work pagina 

Mijn begin van de work pagina heb ik meegenomen naar deze week

## Contact pagina 

Vervolgens ben ik bezig geweest met het bouwen van de contact pagina. Dit was relatief simpel te bouwen omdat het design niet heel ingewikkeld was. 

### to do contact pagina 
- Form 

## Animaties

Eenmaal klaar met de gehele website ben ik animaties gaan maken zoals afgesproken met de H. Ik heb ervoor gekozen om de animaties als laatste te maken omdat deze soms meer tijd kunnen innemen en het voornamelijk belangrijker was om de website te hebben staan. Animaties kunnen altijd later nog toegevoegd worden. 

### Greensock 

Ik heb ervoor gekozen om de animation library greensock te gebruiken. Ik heb hier in het verleden mee gewerkt en dit is tot nu toe goed bevallen. Het heeft een fijne dx experience omdat er genoeg documentatie erover te vinden is. Er is een grote community en dit zorgt er ook voor dat er genoeg informatie te vinden is. 

Animaties die ik heb gemaakt voor deze website 

- Landingspage animation 
- Paralax effect op de images 
- Scroltrigger effect (later vervangen door moving collaborations)
- Moving collaborations 

**Voorbeeld paralax animatie code:**

```js
<script>
	import * as prismicH from "@prismicio/helpers";
	export let uspTitle;
	export let uspImage;
	export let uspDescription;
	export let uspButton;
	export let uspsecondImage;
	export let textColor = `red`;
	export let width = `${4}rem`;
	export let buttonColor = `red`;

	import { onMount } from "svelte";
	import { gsap } from "gsap/dist/gsap";
	import { ScrollTrigger } from "gsap/dist/ScrollTrigger";


	onMount(() => {
		gsap.registerPlugin(ScrollTrigger);  

gsap.utils.toArray(".parralax-wrapper").forEach(function(container) {
    let image = container.querySelector(".pap");
  
    let tl = gsap.timeline({
        scrollTrigger: {
          trigger: container,
          scrub: true,
          pin: false,
        },
      }); 
      tl.from(image, {
        yPercent: -25,
        ease: "none",
      }).to(image, {
        yPercent: 9,
        ease: "none",
      }); 
  });
  gsap.utils.toArray(".parralax-wrapper").forEach(function(container) {
    let image = container.querySelector(".pok");
  
    let tl = gsap.timeline({
        scrollTrigger: {
          trigger: container,
          scrub: true,
          pin: false,
        },
      }); 
      tl.from(image, {
        yPercent: -25,
        ease: "none",
      }).to(image, {
        yPercent: 9,
        ease: "none",
      }); 
  });
	});
</script>
```

# Ontwerpen en Bouwen 

## About us pagina 

Dit was de laatste pagina die gebouwd moest worden. Omdat ik vergeten was om een ontwerp te maken voor deze pagina ben ik een stap terug in de DLC gegaan. Ik heb een simpele about us pagina designed en heb deze vervolgens gebouwd. 

Het ontwerp is hier te vinden: https://www.figma.com/file/YxOtkDMTMzEAgF7ERdyDx1/Luckykat-feedback-3?type=design&node-id=0-1&t=Lu3hM5d1rnuhqDJw-0




# Testen 

## Scrolltrigger

Op de section voor de collaboration had ik eerst een scrolltrigger effect gemaakt die ervoor zorgde dat de collaboration links en rechts van elkaar afschoven. Ik heb bij het testen hiervan ondervonden dat de scrolltrigger ervoor zorgde dat andere paginas laggy werden. Ook zorgde de scrolltrigger ervoor dat de performance op mobiel slechter werd. Een aantal bugs heb ik kunnen fixen, maar ik was niet tevreden over het resultaat op de telefoon.
Ik heb daarom ervoor gekozen om scrolltrigger te verwijderen en hiervoor een wat simpelere animatie neer te zetten. Beide animaties waren goedgekeurd door de opdrachtgever dus dit was geen probleem verder. Mijn animatie is nu een soort marquee animatie die alle bedrijven laat zien waarmee Lucykat gewerkt mee heeft.

Voorbeeld animatie code: 

```js
<script>
	import { onMount } from "svelte";
	import { gsap } from "gsap/dist/gsap";
	import { onDestroy } from "svelte";
	
	onMount(() => {
		const collabAnimation = gsap.fromTo(
			".collabs_item",
			{ x: 0 },
			{
				x: "-40%",
				duration: 25,
				ease: "linear",
				repeat: -1, 
				repeatDelay: 0, 
			}
		);
		const collab2Animation = gsap.fromTo(
			".collabs_items",
			{ x: 0 },
			{
				x: "40%",
				duration: 25,
				ease: "linear",
				repeat: -1, 
				repeatDelay: 0, 
			}
		);
	});
</script>
```


