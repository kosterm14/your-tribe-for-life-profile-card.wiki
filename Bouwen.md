## Problemen
* Ik was in het begin vergeten de opdracht te forken. Ik werkte dus in een bestand dat ik niet naar github kon pushen. Dit zorgde ervoor dat ik opnieuw moest beginnen. Ik vond dit toen op zich niet erg aangezien ik net begonnen was.
* Het bleek dat ik de Prismic slicemachine niet meer kon openen op port:9999 omdat ik die al geopend had met mijn vorige bestand. Ik heb na veel googlen uiteindelijk een [manier gevonden](https://stackoverflow.com/questions/73695265/next-js-how-to-specify-a-port-to-run-start-slicemachine-app-on) om de slicemachine te openen op een andere port. Ik koos hiervoor port:5000.
```
npm run slicemachine -- --port 5000
```
* Het openen van een andere port moest ik handmatig doen met een command. Dit zorgde ervoor dat Svelte en Prismic niet tegelijk aan het runnen waren. Hierdoor werkte ze niet allebei tegelijk. Om dit te fixen moest ik ervoor zorgen dat ik ze tegelijk kon runnen en dit kon ik alleen als ik erachter zou komen hoe ik port:9999 kon gebruiken. Ik heb heel veel gegoogled en kon helemaal nergens op komen. Ik heb de hulpleraar Martijn gevraagd en hij heeft me uiteindelijk het advies gegeven mijn laptop opnieuw op te starten. Dit werkte uiteindelijk.
* Ik kon nu eindelijk Svelte en Prismic tegelijk runnen maar alle wijzigingen die ik maakte werden niet getoont op mijn localhost:5173 zoals het hoorde. De hulpleraar kwam erachter dat mijn mappenstuctuur niet klopte. We testte wat code in een specifieke map en alles wat je hierin bewerkte werkte wel op de localhost. Hij zei me dat ik de overbodige mappen kon verwijderen.
* Ik heb de mappen verwijderd maar nu werkt helemaal niks meer. Ik heb nu opeens 4 errors in mijn Visual Studio Code. Er staat dat verschillende Prismic/Svelte modules niet gevonden kunnen worden. Ik heb geprobeerd het te redden door via GitHub Desktop mijn changes te discarden maar dit was tevergeefs.
* Ik heb alles verwijderd en heb de deeltaak opnieuw geforked. Ik heb SvelteKit en Prismic opnieuw gedownload en begin vanaf 0. Ondanks dit heb ik nu nog steeds een ParsingError. Ik heb weer geprobeerd mijn laptop opnieuw op te starten en krijg nu een andere error. "npm ERR! code ENOENT"
* Ik heb Martijn weer om hulp gevraagd en het probleem was dat ik niet direct in de visitekaart map werkte. Ook was er aangezien ik opnieuw begonnen was geen data meer om naar te verwijzen. Ik heb dit gefixt nu.

## Setup
### Prismic.io
Ik volgde de 4 setup stappen van Prismic. Deze zijn hieronder zichtbaar

https://prismic.io/docs/svelte

<img src= "https://github.com/kosterm14/your-tribe-for-life-profile-card/assets/61830362/1f104465-79b6-4aff-a384-aa38953b9a95" width=20%>
<img src= "https://github.com/kosterm14/your-tribe-for-life-profile-card/assets/61830362/e93317c0-ce31-417a-980a-b2f237bad09d" width=20%>
<img src= "https://github.com/kosterm14/your-tribe-for-life-profile-card/assets/61830362/fa644877-158c-432f-9380-14af135fda0e" width=20%>
<img src= "https://github.com/kosterm14/your-tribe-for-life-profile-card/assets/61830362/3b7ee5bf-6dc4-4a1e-b198-b60ace8da832" width=20%>

Ik runde de volgende regels in mijn terminal
```
npx @slicemachine/init@latest --repository visitekaartjee --starter sveltekit-starter-prismic-minimal
```

```
cd <your-project-name>
```

```
npm run dev
```

### SvelteKit
https://svelte.dev/docs/introduction

Ik heb de Svelte docs gebruikt om Svelte daarna te installeren. Hiervoor runde ik deze regels in de terminal
```
npm create svelte@latest myapp
cd myapp
npm install
npm run dev
```

## Bouwen

### Slicemachine
Ik heb eerst slices aangemaakt in de slicemachine.

<img src= "https://github.com/kosterm14/your-tribe-for-life-profile-card/assets/61830362/5702b9dc-7872-434c-a786-dd6276ed1ca3" width= 50%>

### Prismic
Deze slices heb ik daarna data gegeven in Prismic.

<img src= "https://github.com/kosterm14/your-tribe-for-life-profile-card/assets/61830362/62c37f87-a505-492a-887f-2e39db39feed" width= 50%>

``` svelte
<div class="grid-container">
	<div class="grid">
		<div class="div1">
			<section class="img">
				<PrismicLink field={slice.primary.github_link}>
					<PrismicImage field={slice.primary.image} />
				</PrismicLink>
			</section>
		</div>
		<section class="name">
			<PrismicRichText field={slice.primary.content} />
		</section>
		<section class="github">
			{slice.primary.github_tag}
		</section>
	</div>
</div>
```
Ik roep deze data op in Visual Studio Code.

### Mobile
<img src= "https://github.com/kosterm14/your-tribe-for-life-profile-card/assets/61830362/8ee47b64-31c2-4703-8c92-bc28ba2888d9" width= 20%>

### Desktop
<img src= "https://github.com/kosterm14/your-tribe-for-life-profile-card/assets/61830362/5aa9d91c-57fb-4709-a8e5-eb1043efa2cf" width= 50%>
