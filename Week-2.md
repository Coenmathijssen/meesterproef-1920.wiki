**25 mei t/m 29 mei**

Deze week hebben we alle ideeën op een rijtje gezet. Het was nu (redelijk) duidelijk welke features er in verwerkt moeten worden en hoe de UX van deze flow gaat. Een aantal in de groep gaan deze combinatie van ideeën en concepten digitaliseren, terwijl ik mij vooral op de Spotify API ga focussen. Dit omdat ik hier al ervaring mee heb en zin heb om mijn kennis over het werken met Spotify uit te breiden. 

# 1. Werken met Github
Voordat we flink aan de code kunnen, moeten we eerst allemaal leren om goed samen te werken in Github. Persoonlijk heb ik nooit echt met branches gewerkt, omdat ik nog nooit in groepsverband heb gewerkt binnen één codebase. Gelukkig had Marjolein wel al ervaring met Git in groepsverband. Zij heeft ons dus even een tutorial gegeven van hoe we te werk gingen in verschillende branches en hoe je dit netjes georganiseerd houdt. Heel nuttig, maar het duurde wel even voordat ik het allemaal snapte. Daarom heb ik na de uitleg ook nog even een Youtube tutorial gekeken hoe te werken met git. Dit verliep best moeizaam in het begin. Ik merkte dat we heel veel tijd kwijt waren aan het goed samenwerken, waardoor het echte coderen op de tweede plek kwam. Een tikkeltje frustrerend in het begin, maar snel ging dit beter. Marjolein heeft al onze afspraken opgeschreven in een [handleiding](https://github.com/GloryDaysApp/glorydays/wiki/Git-Guide-voor-Terminal).

# 2. Code afspraken
## 2.1 SCSS
Iedereen was het er over eens om SCSS te gebruiken. Dit omdat we makkelijk globale kleuren kunnen gebruiken, mixins kunnen schrijven, makkelijk code kunnen opsplitsen en kunnen nesten. Persoonlijk vind ik het nesten van CSS heel fijn, omdat dit dezelfde denkwijze volgt als HTML en JS. Zo blijft het consistent in mijn hoofd (ondanks dat het door de linter natuurlijk wordt omgeschreven naar CSS, wat de browser kan lezen). 

We hebben één index.scss file waar alle onderdelen in worden geïmporteerd. Dit bestand zal door de linter worden omgezet in één groot css bestand met alle onderdelen erin verwerkt. Alle andere SCSS bestanden moeten met een underscore worden genoemd. Bijvoorbeeld: _colors.scss. Vervolgens hebben we een aantal globale css bestanden. Zoals:
- _colors.scss (variabelen)
- _reset.scss (alle standaard stijling vanuit css worden weggehaald)
- _mixins.scss (grote stukken css die hergebruikt kunnen worden)
- _global.scss (globale stijling)
- _typography.scss (alles met betrekking tot typografie)
- _variables.scss (een vaste spacing die je aan elementen geeft, zodat dit consistent is)
- components (elk component kent een individueel SCSS bestand voor stijling)

# 2.2 de Github flow
- We zullen werken in verschillende branches. Deze geven we een naam: dev_01_conversational_UI. dev staat voor development, dit kan ook bug zijn. 01 is het issue nummer.
- Nadat een onderdeel werkt merge je je code (dit doe je regelmatig). Op deze manier staat de code veilig voor als er iets met je computer gebeurd en kun je makkelijk terug naar een stabiele versie als iets kapot gaat.
- Als de code klaar is, push je deze en maak je een pull request aan. Deze moet goed gekeurd worden door het team.
- Bij goedkeuring van de pull request wordt de code gemerged naar de master branche. Hier kunnen conflicten door ontstaan.
- Kijk bij een conflict goed wat er op de master staat en wat je hebt gewijzigd. Welk deel code behoud je?
- De code is stabiel en werkt op de master

# 3. Spotify API
Samen met Simone zijn wij team Spotify. Dit omdat wij bij Real Time Web al hebben gewerkt met Spotify en er dus meer kennis van hebben. 

## 3.1 OAuth
Ik ben eerst begonnen met de OAuth flow. Dit is een protocol wat bij veel API's wordt gebruikt. Het is een manier om een veilige handdruk op te zetten, zodat de API weet dat de developer het recht heeft om informatie van de gebruiker op te halen. Ook bijvoorbeeld Facebook en Google maken gebruik van OAuth verificatie. 

Om de OAuth 2.0 voor de Spotify API te gebruiken, heb je de volgende variabelen nodig:
- Client ID
- Client Secret
- Redirect URI

Deze variabelen zijn terug te vinden in het Spotify Developer Dashboard. De Spotify Redirect-URI moet worden ingesteld in uw SPotify-dashboard. Deze URI moet hetzelfde zijn als uw callback-URI. Anders zal de OAuth niet slagen. Het is belangrijk om te onthouden dat deze URI zal veranderen zodra u de applicatie wilt deployen. Daarnaast mogen de Client Id en de Client Secret nooit zichtbaar zijn in Github. Deze kun je  bijvoorbeeld opslaan in een dotenv bestand. Hier is een voorbeeld van hoe wij dit hebben aangepakt;

.env.example
```javascript
CLIENT_ID='client id from your Spotify Developer account'
CLIENT_SECRET='client from your Spotify Developer account'
REDIRECT_URI='redirect URL'
```

### OAuth flow
<img src="https://developer.spotify.com/assets/AuthG_AuthoriztionCode.png" alt="oauth flow Spotify" />

- Stuur de gebruiker naar Spotify en vraag hem toestemming te geven aan de applicatie om zijn of haar Spotify-gegevens in te lezen.
- Spotify keert terug naar de applicatie op een ingestelde callback-URL(redirect URI)
- Doe een verzoek tot de access en refresh token met een fetch, met de daarbij behorende .env gegevens. 
- Nu kun je de Spotify-gegevens van de gebruiker ophalen via een fetch met de ACCESS_TOKEN. 
