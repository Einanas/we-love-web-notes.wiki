# De presentator: [Fenna de wilde](https://pitch.com/public/9a49e0b1-4a97-4e68-9f86-b4f3e537aad9/72c0d114-32c5-404d-bc24-5f315f9b2006)
Zij is een creative front-end developer.
Ze werkt momenteel bij Bakken & Baeck en dat is een Noorse tech-driven design studio.
Voorheen werkte ze bij Build in Amsterdam en dat is een digital agency gefocust om branding, strategie en e-commerce.

## Gebouwde websites
Fenna heeft vaker websites gebouwd voor bedrijfen en ik vind zelf dat zij heel goed werkt in de zin van opmaak, luchtige layout, toegankelijkheid en design.

Zij gebruikt weleens van die leuke simpele (het lijkt simpel maar ik denk het is meer dan dat 💀) CSS animaties.

## Toegankelijkheid
Fenna vindt dat vloeiende animaties veel aandacht krijgt maar dat toegankelijk minder aandacht krijgt wat best een cruciale aspect is van een website.

### Accessibility
* Focus state voor keyboards gebruikers
1. CSS Code: #:focus --> ```.custom-focus```  en  #:focus --> ```.focus-visible```

* Aria Attributes (Accessible Rich Internet Aplications)
HTML CODE: ```<aria-label>``` --> ```<a href="/" aria-label="to homepage">```
1. Aria-controls koppelt bedieningselementen aan het element dat gecontroleerd wordt. 
2. Aria-expanded geeft de status aan van een element dat in- en uitgeklapt worden. Je kan het schakelen tussen twee states: "true" en "false".
3. Aria-live
* Javascript maakt dynamische wijzigingen mogelijk zonder de hele pagina te herladen. Voor blinden die schermlezer gebruiken, worden nieuwe berichten niet automatisch voorgelezen. 
* Aria-live attribuut vertelt de screenreader om dynamische veranderingen (onmiddelijk) aan te kondigen en kent 3 waardes:
> aria-live             
> aria-live="polite"
> aria-live="assertive"

* toegankelijk carousel
1. role="region" --> carousel container of semantisch element section.
2. aria-rolediscription="carousel" hebben een aria-labelledby of aria-label.
3. Met screen readers gebruik je screenreader-output: securety-carousel.
4. Geen ```<li>``` elements gebruiken voor slides. Het is nutteloos voor screenreaders.


* Focus guards en esc key configuratie voor modals en overlays
* Kleur contrast 
1. WAI --> afkorting + site
2. Figma Plugin --> opsporen wat het probleem is
3. Lighthouse --> easy solve
