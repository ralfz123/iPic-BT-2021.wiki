## Custom fonts

Custom fonts zijn hartstikke leuk en mooi en kunnen je site (en branding) erg versterken door het eruit te laten zien als een geheel. Maar, zijn die custom fonts wel zo gebruiksvriendelijk?

### Onderzoek

Custom fonts kunnen een behoorlijk aantal problemen veroorzaken, namelijk:

1.(1) Bij een traag netwerk met een zware site duurt het even voordat het custom font geladen is. Ondertussen laten sommige browsers dan de standaard browser font zien totdat het custom font geladen is en dan veranderen ze direct naar het custom font. Maar in andere browsers zorgt het ervoor dat op het moment dat het custom font aan het laden is er **niks** wordt laten zien totdat het custom font geladen is. Dat is heel slecht voor de UX en PE van de website.

(2) Oplossingen als `rel="preload" as="font"` vragen de browsers de fonts te downloaden zo snel mogelijk. Echter heeft dit een nare invloed op het web font performance en de page load van je website.

(3)(4) De oplossing als de Font Loading API werkt daarintegen wel erg goed. Het nadeel is wel dat je hiervoor een stukje logica moet schrijven voor de vormgeving van je website. Ik vind dat persoonlijk te ver gaan, omdat ik vind dat je je layers van je website gescheiden moet houden.

(5) Het verschil in downloaden van fonts verschilt per browser:

| Browser           | Timout     | FallBack | Swap |
| ----------------- | ---------- | -------- | ---- |
| Chrome 35+        | 3 seconds  | Yes      | Yes  |
| Opera             | 3 seconds  | Yes      | Yes  |
| Firefox           | 3 seconds  | Yes      | Yes  |
| Internet explorer | 0 seconds  | Yes      | Yes  |
| Safari            | No timeout | N/A      | N/A  |

Sources:

1. https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/
2. https://www.freecodecamp.org/news/web-fonts-in-2018-f191a48367e8/
3. https://web.dev/optimize-webfont-loading/
4. https://www.filamentgroup.com/lab/font-events.html
5. https://developers.google.com/web/updates/2016/02/font-display

## Testen

Om te testen hoe je een feature dus kunt uitzetten ga je in de Chrome browser naar de **Web Developer\* icon
<img src="./img/fonts/webdev-icon.png" width=700px/>
Dan ga je naar het tabje **CSS\*\* en klik je op _Disable Linked Style Sheets_
<img src="./img/fonts/disable-font-ss.png" width=700px/>

Op deze manier deactiveer je de verbindingen naar de gelinkte stylesheets en zal dus de custom font wegvallen en vervangen worden door de standaard browser font. Een nadeel van dat alle gelinkte CSS stylesheets gedeactiveerd worden, is dus dat _alle_ styling van de hele website dan ook verdwijnen.

Ik heb ook geprobeerd om dit met een Chrome plugin te doen, genaamd [Disable Web Fonts](https://chrome.google.com/webstore/detail/disable-web-fonts/olmabeadgbpmhllgdkemfdnmkngkbkeg), maar helaas werkte deze plugin niet zoals ik had verwacht. Hij deed namelijk niks 😟.

>

### BNN Vara

Ook heb ik een site gevonden ([BNN Vara](https://www.bnnvara.nl/)) waarbij het inladen van het custom font langer duurt, waardoor je eerst het standaard font ziet totdat het custom font gedownload is en dan pas zie je het custom font. Het effect hierbij is dat de pagina wat schokt en verandert. Dit kan voor een persoon die slechte ogen heeft of gevoelig hiervoor is een naar resultaat opleveren. Ook kan de gebruiker verward worden hierdoor.

<img src="./img/fonts/fontweb-loading.gif" width=700px >

### De Telegraaf

De website [De Telegraaf](https://www.telegraaf.nl/) heeft geen langdurige laadtijd van een font, maar ik heb hier wel gekeken hoe ik het custom font weg kan halen en hoe de website daarop reageert.
Ik heb hier in de head in de Inspector de verbinding naar de stylesheets verwijderd, waardoor ik dus
dit effect kreeg.

Normaal:
<img src="./img/fonts/telegraaf-normaal.png" width=700px >

In `head` de `<link>` van het custom font leeg gemaakt:
<img src="./img/fonts/telegraaf-linked.png" width=700px >

Ook heb ik dit geprobeerd met de Dev Tools: Disable All Styles (all styling weg)

<img src="./img/fonts/telegraaf-all.png" width=700px >

En dit heb ik gedaan met Disabled Linked Style Sheets, maar dan verandert alleen de font-weight/font-size van het font. Dat is opzich niet storend.

<img src="./img/fonts/telegraaf-linked-2" width=700px >


### App.ua
Ik heb op deze website ook even gekeken van www.apps.ua/en, want hier heb ik in Chrome devtools in het tabje Network de custom fonts uitgezet en de laadtijd bekeken van de site met en zonder custom fonts. Tot mijn verbazing zijn de laadtijd van de site met en zonder hetzelfde.

<img src="./img/fonts/app.font.png" width=700px>