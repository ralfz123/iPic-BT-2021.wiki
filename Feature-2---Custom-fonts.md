## Custom fonts
Custom fonts zijn hartstikke leuk en mooi en kunnen je site (en branding) erg versterken door het eruit te laten zien als een geheel. Maar, zijn die custom fonts wel zo gebruiksvriendelijk?

### Onderzoek
Custom fonts kunnen een behoorlijk aantal problemen veroorzaken, namelijk:

1.(1) Bij een traag netwerk met een zware site duurt het even voordat het custom font geladen is. Ondertussen laten sommige browsers dan de standaard browser font zien totdat het custom font geladen is en dan veranderen ze direct naar het custom font. Maar in andere browsers zorgt het ervoor dat op het moment dat het custom font aan het laden is er **niks** wordt laten zien totdat het custom font geladen is. Dat is heel slecht voor de UX en PE van de website.

(2) Oplossingen als `rel="preload" as="font"` vragen de browsers de fonts te downloaden zo snel mogelijk. Echter heeft dit een nare invloed op het web font performance en de page load van je website. 

(3)(4) De oplossing als de Font Loading API werkt daarintegen wel erg goed. Het nadeel is wel dat je hiervoor een stukje logica moet schrijven voor de vormgeving van je website. Ik vind dat persoonlijk te ver gaan, omdat ik vind dat je je layers van je website gescheiden moet houden.

(5) Het verschil in downloaden van fonts verschilt per browser:

| Browser           | Timout        | FallBack | Swap |
| ----------------- |-------------  | -----    | ---- |
| Chrome 35+        | 3 seconds     | Yes      | Yes  |
| Opera             | 3 seconds     | Yes      | Yes  |
| Firefox           | 3 seconds     | Yes      | Yes  |
| Internet explorer | 0 seconds     | Yes      | Yes  |
| Safari            | No timeout    | N/A      | N/A  |

Sources: 
1. https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/
2. https://www.freecodecamp.org/news/web-fonts-in-2018-f191a48367e8/
3. https://web.dev/optimize-webfont-loading/
4. https://www.filamentgroup.com/lab/font-events.html
5. https://developers.google.com/web/updates/2016/02/font-display

## Testen
Om te testen hoe je een feature dus kunt uitzetten ga je in de Chrome browser naar de **Web Developer* icon
<img />
Dan ga je naar het tabje **CSS**

Om te testen hoe lang het custom font erover doet gebruik ik de DevTools van Chrome.  > Network tab

Disable Web Fonts