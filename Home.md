# Human Centered Design

## De opdracht

Nicolette kan beperkt gebruik maken van haar ledematen. Ze gebruikt een rolstoel om zich te verplaatsen, en op haar computer maakt ze gebruik van spraaksoftware en een tekentablet in plaats van een muis. Dit maakt navigeren lastig omdat ze geen snelkoppelingen kan gebruiken. Nicolette houdt zich veel bezig met toegankelijkheid. Daarnaast organiseerd ze veel voor de buurt en voor andere vrijwilligers. Ze is geoloog van beroep geweest en bezoekt graag natuurkundige wonderen. Ook is ze gepassioneerd door de natuur.

### Knippen en plakken zonder klikken

Voor haar werk leest en deelt Nicolette veel stukken tekst op o.a. de website van de gemeente. Het is belangrijk om hier de juiste stukken uit te kunnen halen en door te kunnen sturen.

Zonder rechtermuisknop of snelkoppeling is knippen en plakken bijna niet mogelijk. Ontwerp een manier om met spraak en tekentablet tekst te navigeren, selecteren, te knippen en te plakken.

## Week 1
### Gesprek 1 
De eerste week heb ik helaas niet bij kunnen wonen omdat ik ziek was. Gelukkig is het eerste gesprek met Nicolette Besemer opgenomen. Hierdoor heb ik wel meegekregen wat de groep aan haar heeft gevraagd en wat zij graag als oplossing wilt.

#### Conclusie
Nicolette maakt gebruik van en tekentablet als muis. Omdat zij haar vingers niet kan voelen is het voor haar niet mogelijk om de knoppen op de pen te gebruiken. Ook is het toetsenbord lastig te bedienen en zijn toetscompinaties onmogelijk. Hierdoor is het selecteren en kopiëren van tekst erg lastig voor haar.
Het is aan ons de taak om een systeem te maken waarmee zij gemakkelijk teksten van een website te selecteren en kopiëren. 

## Week 2
Na het terug luisteren van het eerste gesprek ben ik begonnen met het bedenken van eventuele oplossingen voor Nicolette. Omdat het selecteren van de tekst voor haar lastig is heb ik voor het eerste concept bedacht om een knop toe te voegen per paragraaf. Met deze knop kan je de paragraaf in een keer kopiëren.  

![Schermafbeelding van mijn eerste concept](https://github.com/JurienWaijenberg/hcd/blob/6221ebb0def6c0b7a1a4c66200523edbb927b8c4/images/Eerste-concept.png)

### Gesprek 2 
Tijdens het gesprek heb ik Nicolette mijn demo laten zien. Dit heeft ze ook getest met haar eigen tekentablet. Het kopiëren van de tekst ging haar erg goed af. Ondanks dat het goed werkt vindt ze het niet prettig dat ze niet zelf kan bepalen welke teksts ze precies kan kopiëren.

Bij de gesprekken met de rest van de groep kwam naar voren dat ze ook veel moeite heeft met het scrollen op de pagina's. Dit komt omdat de brouwser automatisch de scrollbar laat verdwijnen als er niet gescrolled wordt. Daardoor kan zij de scrollbar niet vast pakken met haar tekentablet. Op dit moment gebruikt zij voornamelijk de pijltjes op het toetsenbord. Dit heeft een aantal nadelen. Het toetsenbord zelf is voor Nicolette al lastig te bedienen en daarnaast is dit een hele trage manier om over webpagina's te navigeren.

## Feedbackgesprek Vasillis
Tijdens het feedbackgesprek met Vasillis heb ik mijn bevindingen vertelt uit het tweede gesprek met Nicolette. Vasillis gaf tijdens dit gesprek de tip om vooral te gaan focussen op het scroll probleem. Dit omdat dit ook erg lastig is voor Nicolette en de meeste in de groep zich focussen om het selecteren en kopiëren van tekst.

Dit ben ik dan ook deze week gaan doen. Met CSS is het vrij gemakkelijk om een scrollbar te stylen zodat hij altijd zichtbaar is. Ook was het niet veel werk om twee knoppen toe te voegen waarmee je door te klikken over de pagina scrolled. Dit heb ik toegevoegd aan de demo website die ik al had, wat goed werkte. Het nadeel is dat dit alleen werkt in de demo die ik heb gemaakt terwijl Nicolette deze oplossing eigenlijk nodig heeft op alle website die ze bezoekt.

Tijdens de gesprekken met andere studenten ben ik er achter gekomen dat het waarschijnlijk niet heel erg lastig is om een eigen chrome extention te maken. Hier ben ik dus onderzoek naar gaan doen. Chrome heeft hier een duidelijke [uitleg pagina](https://developer.chrome.com/docs/extensions/get-started?hl=nl) voor gemaakt waar je vrij snel een basis extention kan downloaden en lokaal kan laten werken in chrome. Dit heb ik zelf ook gebruikt om er achter te komen hoe dit werkt en wat er voor nodig is om het echt te laten werken in je browser.

Na wat uitzoeken en proberen had het voorbeeld van chrome werkend in mijn browser. Omdat een extention niet direct html en css kan toevoegen aan een website heb ik dit opgelost met JavaScript. De extention heeft een manifest.json file waarin wordt gedefinieerd wat de naam, versie, beschrijving van de extention is maar ook welke bestanden er ingeladen moeten worden. Hieronder is te zien met welke code ik mijn JavaScript bestand inlaad. Je geeft dus aan voor welke urls dit van toepassing is en vervolgens welk bestand je wilt inladen.

```json
"content_scripts": [
    {
      "matches": ["<all_urls>"],
      "js": ["scroll.js"]
    }
  ]
```

In het js bestand zelf haalt hij eerst de body op waar hij vervolgens code aan toe voegt. De code bestaat uit een style element om alles te stylen en een divje waar de buttons in zitten. Daarnaast zit er in het zelfde bestand JavaScript waarmee de scroll wordt geregeld. Omdat je niet wilt dat er te veel of te weinig wordt gescrolled op een pagina heb ik gebruikt gemaakt van de onderstaande functie. Wat deze functie doet is dat hij de hoogte van de browser pakt en deze door twee deelt. Dit is het punt waar je naartoe scrolled wanneer je op de knop klikt. Op deze manier creëer je dus een functie waarbij het niet uitmaakt hoe Nicolette haar laptop gebruikt deze altijd naar het juiste punt scrolled zonder content te missen.

```js
function scrollBottom() {
    window.scrollBy(0, window.innerHeight / 2);
}
```

## Week 3
### Gesprek 3

![Schermafbeelding van de extention werkend op een website](https://github.com/JurienWaijenberg/hcd/blob/a633f7b0ace3aa0bb98cd83b70c1682552a8c1cf/images/screenshot-extention.png)

Testen wat goed werkt en wat niet.
Tijdens dit gesprek heb ik de buttons rechts onderin en de vergrote scrollbar kunnen testen. Tijdens het testen kwam ik erachter dat Nicolette de scrollbar heel gemakkelijk kan bedienen. Ze is erg blij met de oplossing, helemaal omdat dit op alle websites werkt.

Omdat het een chrome extention is werkt dit ook in Edge, de browser die Nicolette gebruikt. Ze kan dus de extensie op haar eigen laptop gebruiken. Na het gesprek heb ik dan ook gevraagd of ze bij het laatste gesprek haar laptop mee kan nemen. 


### Feedbackgesprek Eric
Vrijdag middag heb mijn extensie laten zien aan Eric en vertelt hoe het gesprek/test met Nicolette ging. Het verbaasde hem ook dat ze zo gemakkelijk de scrollbar kon gebruiken. Omdat er nog een week is waaraan ik aan dit project kan werken was de vraag, wat ga ik nu doen. Om het selecteren en kopiëren van tekst toe te voegen is een week een beetje te kort. Eric gaf aan dat ik beter opzoek kan gaan naar verbeter punten binnen de extensie zelf. 

Aangezien Nicolette zo gemakkelijk de scrollbar kan gebruiken vroeg ik me af of de knoppen nog wel nodig zijn. Aan de andere kant is dit wel een goeie backup voor waneer de scrollbar niet werkt of toch niet altijd even gemakkelijk blijkt te zijn. Het idee was dus om iets toe te voegen waarbij Nicolette zelf kan bepalen of ze de knoppen wel of niet zichtbaar wilt hebben. Dit moet dan uiteraard opgeslagen worden in de localstorage zodat de instelling bewaard blijft. 

Deze toevoeging heb ik helaas niet uit kunnen werken voor het laatste gesprek.

## Week 4
### Gesprek 4
Woensdag 24 april heb ik het laatste feedback gesprek met Nicolette gehad. Tijdens dit gesprek heb ik mijn idee vertelt over het optioneel maken van de knoppen. Dit is iets wat voor haar geen toegevoegde waarde heeft. Ze vindt het erg fijn als deze knoppen gewoon altijd zichtbaar zijn.

Na het gesprek heb ik even de tijd genomen om mijn extensie toe te voegen aan haar laptop. Dit heb ik gelukkig werkend gekregen. 

## Conclusie
Ik denk dat dit een erg geslaagd project is geweest. Naast dat het voor mij erg leerzaam is geweest om een keer echt specifiek voor 1 iemand te ontwerpen is het eind product ook iets geworden waar ik trots op kan zijn. Het idee van de opdracht was om een prototype te maken voor Nicolette. Omdat ik me alleen heb gefocust op het scrollen, is er tijd vrij gekomen waardoor ik niet alleen een prototype heb kunnen maken maar ook een werkend product. 

Wat het voor mij echt een geslaagd project maakt is het feit dat ik iemand heb kunnen helpen met een probleem die zich dagelijks voor doet waar ze nu geen of nauwelijks last meer van heeft.