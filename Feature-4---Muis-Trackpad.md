## Mouse/Trackpad
Een website moet toetsenbord toegankelijk zijn. Op het moment dat een gebruiker niet in staat is om de muis/trackpad te gebruiken, kan diegene dat alleen nog doen met het toetsenbord. Daarom moet een website altijd toetsenbord toegankelijk zijn.

### Onderzoek

## Oplossing
Het is de bedoeling dat je de website bestuurt met de `tab` button op je toetsenbord. Hierdoor kun je door heel de website 'tabben' over alle elementen die 'tab-baar' zijn. Als je dan op een link wilt 'klikken' en hij is geselecteerd met de tab, dan druk je op enter en dan zal je naar de link gaan.

 Daarvoor moet de ontwikkelaar van de website wel goed naar gekeken hebben dan. Je kunt dit namelijk oplossen door op elke html tag het attribuut `tabindex="{number}"` toe te voegen. Als waarde geef je een number mee. Als je `0` mee geeft, is het element **niet** tab-baar, maar als je `1` of groter meegeeft is het **wel** tab-baar.