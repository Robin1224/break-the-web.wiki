Ik heb mijn tests uitgevoerd op de website van een lokale supermarkt. De URL van deze website is https://defoodlovers.com/

## Lighthouse Performance

![image](https://github.com/Robin1224/break-the-web/assets/81151231/55908c45-c059-469c-836c-baf17f7c5006)

### First Contentful Paint

De First Contentful Paint is hoe lang het duurt voordat er iets op het scherm te zien is. Op de geteste pagina is dit 3.3s, wat een erg lage score is. Dit kan verbeterd worden door bijvoorbeeld bepaalde assets te optimaliseren, zo is het CSS bestand van de pagina bijvoorbeeld bijzonder groot.

### Largest Contentful Paint

De Largest Contentful Paint is het punt wanneer de homepagina volledig geladen is. Op de geteste pagina is dit 4.0s, wat wederom een erg slechte score is. Dit kan verbeterd worden door bijvoorbeeld grote componenten te optimaliseren. De subtitel voor de header duurt bijvoorbeeld 0.7s om te laden, terwijl het alleen een stukje tekst is.

### Total Blocking Time

De Total Blocking Time is hoe lang de main thread na het laden van de FCP geblokkeerd wordt omdat het overbelast is, waardoor er geen input van de gebruiker gelezen kan worden. Dit was 1,330ms op de pagina, wat ook een slechte score is. Dit kan verbeterd worden door minder third-party code te gebruiken. De thread was namelijk ongeveer een volledige seconde geblokkeerd door third-party Google code.

### Cumulative Layout Shift

De Cumulative Layout Shift is hoe veel de content op de pagina rondspringt tijdens het laden en renderen, wat vervelend is voor gebruikers. De score hiervoor is 0.124, wat niet goed is, maar het kan ook veel erger. Dit kan verbeterd worden door bijvoorbeeld de DOM kleiner te maken, omdat deze excessief groot is op de pagina.

##