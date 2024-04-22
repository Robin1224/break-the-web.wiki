Ik heb mijn tests uitgevoerd op de website van een lokale supermarkt. De URL van deze website is https://defoodlovers.com/

## Lighthouse Performance

![image](https://github.com/Robin1224/break-the-web/assets/81151231/70518341-899a-45b7-aa93-42902edf529c)

### First Contentful Paint

De First Contentful Paint is hoe lang het duurt voordat er iets op het scherm te zien is. Op de geteste pagina is dit 3.3s, wat een erg lage score is. Dit kan verbeterd worden door bijvoorbeeld bepaalde assets te optimaliseren, zo is het CSS bestand van de pagina bijvoorbeeld bijzonder groot.

### Largest Contentful Paint

De Largest Contentful Paint is het punt wanneer de homepagina volledig geladen is. Op de geteste pagina is dit 4.0s, wat wederom een erg slechte score is. Dit kan verbeterd worden door bijvoorbeeld grote componenten te optimaliseren. De subtitel voor de header duurt bijvoorbeeld 0.7s om te laden, terwijl het alleen een stukje tekst is.

### Total Blocking Time

De Total Blocking Time is hoe lang de main thread na het laden van de FCP geblokkeerd wordt omdat het overbelast is, waardoor er geen input van de gebruiker gelezen kan worden. Dit was 1,330ms op de pagina, wat ook een slechte score is. Dit kan verbeterd worden door minder third-party code te gebruiken. De thread was namelijk ongeveer een volledige seconde geblokkeerd door third-party Google code.

### Cumulative Layout Shift

De Cumulative Layout Shift is hoe veel de content op de pagina rondspringt tijdens het laden en renderen, wat vervelend is voor gebruikers. De score hiervoor is 0.124, wat niet goed is, maar het kan ook veel erger. Dit kan verbeterd worden door bijvoorbeeld de DOM kleiner te maken, omdat deze excessief groot is op de pagina.

### Speed Index

De speed index is een algemene meting van hoe lang het duurt voor de content is getoond voor de gebruiker. Op de geteste website was dit 11.1s, wat een erg slechte score is.

### Diagnostics

De meest belangrijke diagnostics waren als volgt:

- Eliminate render-blocking resources
- Minimize main-thread work 
- Reduce the impact of third-party code 
- Largest Contentful Paint element 
- Use HTTP/2 
- Reduce JavaScript execution time 
- Avoid large layout shifts 
- Enable text compression 
- Reduce unused CSS 

## Muis/Trackpad

Zonder muis of trackpad is de website nog wel bruikbaar, maar is het een stuk lastiger. Eigenlijk is vrijwel de hele website nog wel bereikbaar, en is alles nog wel interactief, maar geen van de elementen op de pagina heeft een hover state, waardoor het ontzettend lastig is om je te oriënteren en de juiste elementen aan te 'klikken'.

## Javascript

Zonder Javascript werkt de website grotendeels nog wel, maar is veel van de styling kapot. De achtergrond foto in de hero sectie is bijvoorbeeld weg, en sommige fonts laden niet. De formulieren op de pagina werken echter nog wel, inclusief de input validation. Ongeveer halverwege de pagina is een image gallery, waarbij je foto's op groter formaat kunt openen, en dit is ook stuk zonder javascript. Wanneer je op een foto klikt, word je weer naar de top van de pagina gezet.