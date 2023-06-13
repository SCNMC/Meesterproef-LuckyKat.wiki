# Bouwen 

## Homepage 

### To do 

- Header 
- Hero 
- Unique selling points 
- Collaborations 
- Call to action 
- Footer 

## Work pagina 

 To do 

- Hero 
- Videos

## Opzet sveltekit 
<img width="226" alt="Schermafbeelding 2023-06-01 om 13 49 40" src="https://github.com/SCNMC/Meesterproef-LuckyKat/assets/90189750/1ae6de59-3ae9-4963-9bbe-a43ed9b02fb0">

## Hoe heb ik te werk gegaan

Ik ben begonnen met het opzetten van een sveltekit project. Daarna heb ik mijn folders gestructureerd. Vervolgens met ik mobile first begonnen met bouwen van boven naar beneden. Ik ben met de header begonnen en daarna de hero etc. In het verleden ben ik altijd begonnen met het bouwen van mijn componenten en pas daarna voegde ik content toe vanuit prismic. Ik heb gemerkt dat dit meer tijd inneemt omdat ik altijd wel errors kreeg met het renderen van data en de styling van het component erna. Daarom ben ik eerst begonnen met het fetchen en renderen van data vanuit prismic. Eenmaal gelukt ben ik begonnen met het bouwen van de componenten die data bevatten uit prismic. 

Voor de homepage ben ik een 2 weken ongeveer bezig geweest. Wat het langst heeft geduurd om te bouwen waren de videos op de homepagina. De iframe tag waarin ik de video wou ophalen gaf al een eigen inline styling mee waardoor het lastig was om de iframe te stylen naar wens. Ik heb een oplossing gevonden op het internet waardoor dit wel gelukt is. 

Verder was het lastig om een video te embedden uit youtube met prismic. De youtube embed link is volgens prismic geen geldige Oembed link. Ik heb zelf meerdere links geprobeerd en veel opgezocht maar dit is niet gelukt. Uiteindelijk ben ik naar Vimeo gegaan waar de links prima werken. Wel zit hier een limiet op van 2 video voor de gratis versie.  

Omdat ik al een header en footer had gemaakt was de work pagina makkelijk om te maken. Het enige wat ik moest maken was een simpele hero. Daarnaast heb ik een grid gemaakt waar alle videos van werk dat is gemaakt door Luckykat te zien is.

## Kenmerken 

Een belangrijke gedeelde van de homepage waren de unique selling points afgekort USP's. De USP's zijn er om de gebruiker begrip te laten krijgen over het bedrijf, tevens laat de usp zien wat het bedrijf te bieden heeft. Mijn ontwerp van de USP heeft verschillende kleuren. Ik moest daarom een manier bedenken om het component voor de usp die videos bevat 1 keer te schrijven. 

Voorbeel Usp component:

```js
<script>
	import * as prismicH from "@prismicio/helpers";
	export let uspTitle;
	export let uspImage;
	export let uspDescription;
	export let uspButton;
	export let textColor = `red`;
	export let width = `${4}rem`;
	export let buttonColor = `red`;
	export let uspVideo;
</script>
```
Ik maak hier een prop aan voor de kleur van de text en de button. Zowel de tekst als de button hebben verschillende kleuren, en ik laat dit component 2 keer zien in mijn website. 

```html
<section>
	<h2>{@html prismicH.asText(uspTitle)}</h2>
	<div class="divie">
		<div>
			<iframe
				src={uspVideo}
				title="Iframe-video"
				frameborder="0"
				allow="autoplay; fullscreen; picture-in-picture"
				allowfullscreen
				style="position:absolute;top:0;left:0;width:100%;height:100%;"
				autopause="0"
			/></div
		>
	</div>
	<div class="info">
		<p style="--color:{textColor};--width:{width}"
			>{@html prismicH.asHTML(uspDescription)}</p
		>
		<button style="--color:{buttonColor};--width:{width}"
			><a href="">{@html prismicH.asHTML(uspButton)}</a>
			<img src="/assets/arrowup.png" alt="arrowicon" /></button
		>
	</div>
</section>
```
in de html geef ik een custom css property mee aan de P en de button.
```css
p {
		background: var(--color);
		color: white;
		padding: 1em 2em;
	}
	button {
		display: flex;
		flex-direction: row;
		justify-content: center;
		align-items: center;
		padding: 4em;
		font-size: 0.8em;
		gap: 1em;
		background: var(--color);
	}
```
In de css geef ik de background mijn aangemaakte variable die ik in de html heb meegegeven. 

```html
<Uspsvideo
	textColor="#6A5ACD"
	buttonColor="#FFDB58"
	uspTitle={document[1].data.title}
	uspVideo={document[0].data.video.embed_url}
	uspDescription={document[1].data.description}
	uspButton={document[1].data.infobutton}
/>
<Uspsvideo
	textColor="#008080"
	buttonColor="#FF6F61"
	uspTitle={document[2].data.title}
        uspVideo={document[2].data.video.embed_url}
	uspDescription={document[2].data.description}
	uspButton={document[2].data.infobutton}
/>
```
In mijn page.svelte kan dit de p en de button nu verschillende kleuren geven. 

# Integreren en Testen 

Ik heb aan het begin al gelijk een vercel link aangemaakt. Hierdoor kon ik ook testen hoe dit voor gebruikers eruit kwam te zien. Deze week kwam ik tijdens het testen een aantal issues tegen:

Test issues: 

- Youtube embed werkt niet
- Iframe geeft inline styling mee 

Mijn oplossingen was om videos vanuit Vimeo te embedden, dit werkt namelijk wel. De iframe issue heb im opgelost door dit op te zoeken op het internet. Daar kwam ik een oplossing tegen die ervoor gezorgd heeft dat ik mijn iframe responsive kreeg. 
