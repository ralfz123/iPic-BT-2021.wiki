## Mouse/Trackpad
Een website moet toetsenbord toegankelijk zijn. Op het moment dat een gebruiker niet in staat is om de muis/trackpad te gebruiken, kan diegene dat alleen nog doen met het toetsenbord. Daarom moet een website altijd toetsenbord toegankelijk zijn.

### Problemen
Problemen die gebruikers ondervinden als ze een website zonder muis/trackpad besturen zijn:
- Een link niet kunnen drukken of helemaal niet kunnen selecteren eerst

## Oplossing
Het is de bedoeling dat je de website bestuurt met de `tab` button op je toetsenbord. Hierdoor kun je door heel de website 'tabben' over alle elementen die 'tab-baar' zijn. Als je dan op een link wilt 'klikken' en hij is geselecteerd met de tab, dan druk je op enter en dan zal je naar de link gaan.

Daarvoor moet de ontwikkelaar van de website wel goed naar gekeken hebben dan. Je kunt dit namelijk oplossen door op elke html tag het attribuut `tabindex="{number}"` toe te voegen. Als waarde geef je een number mee. Als je `0` mee geeft, is het element **niet** tab-baar, maar als je `1` of groter meegeeft is het **wel** tab-baar. Er is een mooi artikel die hierover meer uitlegt ([Using tabindex](https://developers.google.com/web/fundamentals/accessibility/focus/using-tabindex)).

In dit artikel [Keyboard Only](https://www.accessibility-developer-guide.com/knowledge/keyboard-only/browsing-websites/#interacting-with-a-website) staat ook uitgelegd waarvoor bepaalde buttons op je toetsenbord zijn om een website te besturen.

## Testen
Een manier om dit te testen is door gewoon je muis/trackpad af te plakken met ducktape en de website te proberen te bedienen met je toetsenbord. Je begint bij het indrukken van de `Tab` button en dan kijk je waar je naartoe kan gaan op de website. Als dit niet goed werkt of je kan een link niet selecteren met de `Tab` button, dan is dit **geen** goede tab-bare website.

### Website: https://bradfrost.com/blog/post/atomic-web-design/
Hoewel Brad Frost zich bezig houdt met design, zie ik toch dat zijn site niet lekker te bedienen is met het toetsenbord. Wel gaat de navigatie en de links goed, maar om een koptekst te selecteren, gaat niet. Ik vind dat wel nodig, dat als je een artikel leest, je dan eindigt bij het volgende kopje. Zo weet je als lezer waar je bent op de pagina

<img src="./img/mouse/bradfrost.png" width=600px>

### Website: https://www.nike.com/nl/en/
Nike doet het daarentegen erg goed, je kan elk item selecten met de tab button. Zowel de links, navigatie als de afbeeldingen van de producten

Het valt mij op dat sommige grote bedrijven dit wel toepassen, maar andere dan weer niet. Ik vraag me toch af waar dit aan kan liggen.