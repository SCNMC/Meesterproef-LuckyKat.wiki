# Analyseren 

In deze sprint heb ik een afspraak gemaakt met mijn opdrachtgever om een briefing te krijgen. Van tevoren had ik minimale informatie over het bedrijf en de opdracht dus heb ik een een standaard debriefing document opgesteld en aan hand daarvan vragen gesteld over de opdracht. De debriefing is hier te vinden: 

## Voorwaarden 

- Mobile first bouwen 
- Witte achtergrond met veel kleuren (huisstijl)
- Een pakkende begin animatie 
- Paralax animatie voor beelden
- Homepage met unique selling points
- Contact pagina 
- About us pagina 
- Work pagina



## Keuzes framework

- Sveltekit 
- Astro.js 

Sveltekit is een SSR framework en Astro.js ook. SSR websites runnen sneller als de html renderd word op de server. Astro heeft daarnaast wel een wat hogere learing curve dan sveltekit. Beide leveren hoe dan ook een hoge performance. Mijn keuze is uiteindelijk naar sveltekit gegaan omdat dit een fijne DX heeft. Ik heb Astro uitgetest en ben erachter gekomen dat dit meer tijd kost om te leren, er is ernaast weinig documentatie te vinden over het gebruik met prismic. Verder heb ik sveltekit al eerder gebruikt in combinatie met prismic en dit heeft een fijne werking.

Gevolg van deze keuze is dat mijn website minder snel zal werken dan als ik dit met astro zal bouwen, astro is namelijk een content-focused we. Maar afhankelijk van het type website dat ik bouw is sveltekit een prima keuze en zal mijn website mits goed gebouwd ook een goede performance hebben.
## Keuze CMS 

- Prismic 

Primsic is een gebruiksvriendelijke cms die makkelijk te gebruiken is voor zowel de gebruiker als developer. Er is geen technische ervaring nodig om prismic te leren en tevens heeft het ook een fijne developer experience op veel gebieden. Dit maakt prismic dus een geschikte cms voor een opdrachtgever die bijvoorbeeld geen technische ervaring heeft. 

Mijn keuze voor Prismic met Sveltekit heeft 1 gevolg. Namelijk dat er geen gebruik van de slicemachine gebruik gemaakt kan worden. Hierdoor kunnen slices in de websites niet verplaats worden. Deze website heeft een vaste layout waarbij het niet nodig is om sections te gaan verplaatsen. Vandaar dat mijn keuze naar Sveltekit in combinatie met prismic gaat. 
## Keuze animation library 

- Greensock 

Mijn keuze voor het maken van de animaties gaat naar de library GSAP oftewel Greensock. Ik heb deze library gekozen omdat het een fijne dx heeft en er een grote community is. Er is veel informatie te vinden over het maken van animaties. Verder heeft Greensock een goede documentatie die je goed ondersteund in het vinden van info. 

