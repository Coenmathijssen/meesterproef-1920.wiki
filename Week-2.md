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

Eerst heb je een url (overgenomen van Spotify) waarbij de gebruiker naar Spotify wordt gestuurd. Daarin staat informatie over welke data ik wil inlezen van de gebruiker:

```javascript
module.exports = (req, res) => {
    const scopes = encodeURIComponent('user-read-private user-read-email user-library-read streaming');
    res.redirect('https://accounts.spotify.com/authorize' + '?response_type=code' + '&client_id=' + process.env.SPOTIFY_CLIENT_ID + (scopes ? '&scope=' + encodeURIComponent(scopes) : '') + '&redirect_uri=' + encodeURIComponent(process.env.SPOTIFY_REDIRECT_URI));
};
```

Vervolgens klikt de gebruiker op de knop waarbij hij toestemming verleend. Dan wordt de gebruiker teruggestuurd naar een callback. Hierin kan ik de ACCESS_TOKEN en REFRESH_TOKEN verkrijgen. Met deze tokens kan ik vervolgens data gaan opvragen van de gebruiker. Bij het verkrijgen van de tokens moet je een fetch doen met een aantal headers. Deze staan beschreven binnen de Spotify documentaties. Wanneer je dit request juist uit stuurt, krijg je de ACCESS_TOKEN en REFRESH_TOKEN terug. De ACCESS_TOKEN verloopt na een uur. Daarna kan je weer een nieuwe ophalen met de REFESH_TOKEN. 

```javascript
const fetch = require('node-fetch');
const queryString = require('query-string');

const { SPOTIFY_REDIRECT_URI, SPOTIFY_CLIENT_SECRET, SPOTIFY_CLIENT_ID } = process.env;

module.exports = async (req, res) => {
    const code = req.query.code;
    const queryObject = {
        grant_type: 'authorization_code',
        code: code,
        redirect_uri: SPOTIFY_REDIRECT_URI
    };

    const fetchOptions = {
        method: 'POST',
        headers: {
            'Content-Type': 'application/x-www-form-urlencoded',
            'Authorization': `Basic ${encodeToBase64(`${SPOTIFY_CLIENT_ID}:${SPOTIFY_CLIENT_SECRET}`)}`
        }
    };

    const query = queryString.stringify(queryObject);
    const url = `https://accounts.spotify.com/api/token?${query}`;

    try {
        const spotifyResponse = await fetch(url, fetchOptions);
        const data = await spotifyResponse.json();

        console.log('succesful: ', data);

        // Set age of cookie access_token to 1 hour
        res.cookie('ACCESS_TOKEN', data.access_token, { maxAge: 3600000 });
      
        res.cookie('REFRESH_TOKEN', data.refresh_token);

        res.redirect('/memories-overview');
    } catch (err) {
        console.log('error verifying: ', err);
        res.send(err);
    }
};

function encodeToBase64(text) {
    return new Buffer.from(text).toString('base64');
}
```

Om de verlopen ACCESS_TOKEN op te halen gebruik ik een soortgelijk proces. Ik haal met deze functie de refresh token uit de cookies. Vervolgens stuur ik weer een fetch uit naar Spotify met de juiste headers. Met de dotenv SPOTIFY_CLIENT_SECRET, SPOTIFY_CLIENT_ID en de REFRESH_TOKEN kan je vervolgens weer een nieuwe ACCESS_TOKEN ophalen. Ik check bij elke pagina wissel of de token nog bestaat, en anders run ik deze functie asynchroon:

```javascript
const fetch = require('node-fetch');
const queryString = require('query-string');

const { SPOTIFY_CLIENT_SECRET, SPOTIFY_CLIENT_ID } = process.env;

module.exports = async (req, res) => {
    const refreshToken = req.cookies.REFRESH_TOKEN;

    const query = queryString.stringify({
        grant_type: 'refresh_token',
        refresh_token: refreshToken
    });

    const options = {
        method: 'POST',
        headers: {
            'Content-Type': 'application/x-www-form-urlencoded',
            Authorization: `Basic ${encodeToBase64(
                `${SPOTIFY_CLIENT_ID}:${SPOTIFY_CLIENT_SECRET}`
            )}`,
        },
    };
    const url = `https://accounts.spotify.com/api/token?${query}`;

    try {
        const response = await fetch(url, options);
        const data = await response.json();

        // Store acces_token as cookie, with an expiring date of 1 hour
        res.cookie('ACCESS_TOKEN', data.access_token, {
            maxAge: 3600000
        });

    } catch (err) {
        console.log('error getting refresh token: ', err);
        res.send(err);
    }
};

function encodeToBase64(text) {
    return new Buffer.from(text).toString('base64');
}
```

Belangrijk om te vermelden is dat dit allemaal server side acties zijn. Deze acties gebeuren dus als een bepaalde url in express wordt gehit.

## 3.2 Spotify muziek afspelen via sockets
Eerst hadden Simone en ik bedacht om het afspelen van muziek via sockets te laten verlopen. Dus als het event playSong wordt afgevuurd, wordt de data van een nummer opgehaald en afgespeeld. Dit ziet er als volgt uit:

```javascript
const server = require('../server.js');
const socket = require('socket.io');

// Socket setup
const ioInstance = socket(server);

ioInstance.on('connection', function () {
    console.log('Halllooooooo coen');

// Get song
socket.on('getSong', function (id) {
    socket.emit('getTokens', id);
    socket.broadcast.emit('getTokens', id);
});

// Play song
socket.on('playSong', function (myObject) {
    // Fetch for streaming spotify to play a track
    fetch('https://api.spotify.com/v1/me/player/play', {
        method: 'PUT',
        headers: {
            'Content-Type': 'application/json',
            Authorization: `Bearer ${myObject.accessToken}`,
        },
        body: JSON.stringify({
            uris: [`spotify:track:${myObject.id}`],
            title: [`spotify:track:${myObject.name}`],
        }),
    }).then(async (response) => {
        tracksData = await response.json();
        if (response.status == 403) {
            socket.emit(
                'server message',
                'Server: You dont have a spotify premium account.You can chat with people but you cant listen to the party music.'
            );
        }
        if (response.status == 404) {
            socket.emit(
                'server message',
                'Server: We cant find an active device please open your spotify application on your own device and start a random track to active the session.'
            );
        }
    });
});
});


module.exports.listen = function (server) {
    io = socket.listen(server);

    io.on('connection', function () {
        console.log('.....');
    });

    return io;
};
```
Na de meeting met de opdrachtgevers kwamen we erachter dat dit niet ideaal werkt voor hun. Het is namelijk zo dat als je muziek afspeelt via sockets, dat het daadwerkelijke afspelen via Spotify zelf gaat. Gevolg hiervan is dat je Spotify te allen tijden open moet hebben staan (beide op mobiel en desktop). Dit druist in tegen het principe dat de webapp laagdrempelig moet zijn. Nu moet je namelijk rekening houden met twee apps. Dit werkt verwarrend, omdat het nu niet meer een geheel is. Valide punten en helemaal mee eens. Dus we moeten volgende week op zoek gaan naar iets anders. Wel een beetje zonde van onze tijd, maar deze code kan altijd nog van pas komen!

## 3.3 Muziek zoeken en afspelen
Om de bovenstaande code echt werkend te krijgen. Moet het gekoppeld worden aan een formulier. Ik heb de een input gemaakt waarbij je een tekst kan invoeren. Vervolgens is er een submit knop waarbij de data naar de server wordt gestuurd. Deze data wordt meegegeven aan de functie die via sockets de muziek zoekt binnen Spotify. Deze geeft de Spotify data terug waarmee je daadwerkelijk het nummer kan gaan afspelen. Hier heb ik de volgende functie voor geschreven:

```javascript
module.exports = (req, res) => {
    if (req.cookies.ACCESS_TOKEN) {
        search(req.body.song, req.cookies.ACCESS_TOKEN).then(data => {
            const cleanedData = cleanData(data);
            console.log(cleanedData);
            res.send(data);
        });
    } else {
        getRefreshToken(req, res).then(ACCESS_TOKEN => {
            // Run search with query
            search(req.body.song, ACCESS_TOKEN).then(data => {
                const cleanedData = cleanData(data);
                console.log(cleanedData);
                res.send(data);
            });
        });
    }
    console.log(req.cookies.ACCESS_TOKEN);
};

async function search(searchQuery, token) {
    const spotifyToken = token;
    const song = searchQuery;

    const url = `https://api.spotify.com/v1/search?q=${song}&type=track,artist`;
    const headers = {
        method: 'GET',
        headers: {
            'Accept': 'application/json',
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${spotifyToken}`
        }
    };

    const response = await fetch(url, headers);
    const data = await response.json();
    return data;
}
```

## 4. Data cleaning
Nu hebben we succesvol data opgehaald wanneer de gebruiker muziek aan het zoeken is. Alleen geeft Spotify een enorme hoeveelheid data terug. Een groot deel daarvan hebben we helemaal niet nodig. Daarom moeten we eerst nog even de data opschonen. Aan de ene kant willen we artiesten opslaan, en aan de andere kant de nummers. Daarom hebben Simone en ik een functie geschreven die de kern van de informatie opslaat van beide muziek en nummers. Alle andere metadata kunnen we weggooien. De kern van de data:
- Id. Met het id van een nummer of artiest kan je het weer terugvinden bij het afspelen van een nummer. Deze id heeft Spotify nodig om iets te vinden.
- Name. Dit is de naam van het nummer.
- Artists. De artiesten die het nummer hebben gemaakt.
- imageSmall. De thumbnail foto van de artiest of het album
- imageLarge. Idem dito, maar dan groot.

Om deze data op te slaan, hebben we de volgende functie geschreven:
```javascript
function cleanData (data) {
   let cleanedData = {
       artists: null,
       tracks: null
   };
 
   if (data.artists) {
       const artists = data.artists.items.map(item => {
           return {
               'id': item.id,
               'name': item.name,
               'imageSmall': item.images.length > 0 ? item.images[1].url : null,
               'imageLarge': item.images.length > 0 ? item.images[0].url : null,
               'genres': item.genres
           };
       });
       cleanedData.artists = artists;
 
   } if (data.tracks) {
       const tracks = data.tracks.items.map(item => {
           if (item.type === 'track') {
               let artists = item.artists.map(artist => {
                   return artist.name;
               });
          
               return {
                   'id': item.id,
                   'name': item.name,
                   'external_urls': item.external_urls.spotify,
                   'artists': artists,
                   'imageSmall': item.album.images.length > 0 ? item.album.images[1].url : null,
                   'imageLarge': item.album.images.length > 0 ? item.album.images[0].url : null
               };
           }
       });
       cleanedData.tracks = tracks;
   }
   return cleanedData;
}
 
module.exports = { cleanData };
```

## 5. Linter
Om zo consistent mogelijk samen te werken hebben we ESLint en Stylelint gebruikt. Dit zijn tools (oftwel: linters) die ervoor zorgen dat onze “code syntax” consistent blijft. ESLint is voor JavaScript is Stylelint is voor CSS. 

Voor ESLint hebben wij de volgende regels opgesteld:
1. 4 indents (tab)
2. enkele quotes
3. semicolon aan het einde van een regel code
4. maken gebruik van ES6

Deze zijn allemaal verwerkt in een config file hieronder:

<img src="https://lh3.googleusercontent.com/Ht6gTzDcl_lCDsG13_dhKw00xCsaZhVxPqu0bwjaslKyrgnzR4hWld9JrP4SYx2boim30HbAMTZ9InBvdxB9TY24_16g5Qw-cXPyrAaq11Z7Anm2rIFFtibEqkixMQeImSoD5HM" alt="linter config" />

Voor Stylelint hebben wij de volgende regels opgesteld:
1. een SCSS bestand eindigt altijd met een nieuwe regel
2. properties staan in een block op alfabetische volgorde
3. bij het schrijven met decimale getallen die beginnen met een 0, kan deze weggelaten worden (dus `.5em` in plaats van `0.5em`)

Verder hebben we nog zelf een regel toegevoegd dat er gewerkt moet worden met 4 indents (tabs):

<img src="https://lh4.googleusercontent.com/TDEfn1nKXIUoQ6aXdA72lFRQrqcimRJjKPV9XCqmqoS1B8GI_kncXbXTzBM6_Xs-2eHIeB7lzRvSz460S3mLNYlGhiFFYurLTfZhYCzqTlExKLeTI3Fcy4LP5svqifqomxftlMM" alt="linter config" />

## 6. Extra features schetsen
Op basis van de feedback hebben we besloten om ons te focussen op een paar extra features: 
1. We willen specifiek vragen naar persoonlijke dingen (muzieksmaak, genre of decennium) als de gebruiker een profiel aanmaakt. 
2. Toon de UI van de muzieknummers meer in een conversational UI (het lijkt nu een beetje op Spotify).
3. Voeg tags en/of emoties toe aan herinneringen.
4. Maak de herinneringen meer laagdrempelig. Ga van simpel naar complex. Hoe kan je minder gedetailleerde herinneringen goed opslaan?

We hebben schetsen gemaakt voor elke feature, zodat we hier weer goede ontwerp keuzes uit kunnen nemen.

![schets1](https://user-images.githubusercontent.com/43337909/86010864-46ecdc00-ba1c-11ea-8e9d-5cd491b7f49d.png)
![schets2](https://user-images.githubusercontent.com/43337909/86010861-46544580-ba1c-11ea-888e-7f7cb33642ca.png)
![schets3](https://user-images.githubusercontent.com/43337909/86010855-43f1eb80-ba1c-11ea-9a15-74b721f9932a.png)

## 7. Code review
**Vraag**: Hoe loop je elkaar niet in de weg wanneer je werkt in dezelfde module?

**Antwoord van Janno**: De kern is om taken zo klein te maken, dat je nooit in dezelfde branch werkt. Maak taken zo minimaal dat je het altijd zo kan opsplitsen dat je niet aan hetzelfde hoeft te werken. Dan ga je namelijk code door elkaar heen schrijven en wordt het inefficiënt. Daarom is het ook zo belangrijk om heel modulair te werken. Zo kan je alles ook opsplitsen in meerdere files en loop je elkaar niet weg.

## 8. Design review
**Vraag**: Consistentie v.s reachable buttons, wat is beter?

**Antwoord van Vasilis**: Hierbij is niet echt een goed of fout antwoord. Beide is belangrijk. Je kan er maar op één manier echt goed achter komen, en dat is door te testen. Helaas zijn we nog niet zover. Maar specifiek ging het over de muziek balk die opeens van onder naar boven verplaatst. Een goede oplossing hiervoor is sowieso om de verplaatsing te laten zien met een animaties. Dat is een stuk fijner voor de UX.

## 9. Gesprek met de opdrachtgever
- Check of Spotify werkt zonder dat de app geopend is.
- kan je content van Spotify gebruiken zonder dat je de app daadwerkelijk gebruikt wordt? > 2 toepassingen is misschien een beetje complex. Misschien kan Spotify op de achtergrond draaien, en dat het bijna onzichtbaar is dat je met Spotify werkt. Wat betekent dit voor de UX?
- Misschien je de gebruiker laten focussen op het scherm, en dan de onderste balk met drie knoppen weglaten. Dan is je scherm misschien wat rustiger. (Geen afleiding)
- De Spotify balk bovenaan kan meer een onderdeel zijn van de conversatie. Het is meer een kwestie van de vorm. Het moet niet op een menu optie lijken > maar meer een conversational flow.
- Het lijkt misschien logischer om de Spotify balk helemaal naar beneden te trekken. Het toetsenbord klapt er dan overheen als je gaat typen.
- Terug naar “muziekzoek scherm” ofzo, klinkt beter dan terug naar conversatie. Bedenk een goed woord.
- Vervang het woord “herinnering” door het antwoord van de vorige vraag (titel)
- Focus voor nu op de verzorgers (iemand zie helder is en weet hoe die met de applicatie kan omgaan). Interacteren met een patient is misschien lastiger.
- Misschien kan je de patient voor een klein deel laten interacteren met de app. Bijvoorbeeld met de vraag: “hoe voel je je?” en dan kan de patient zelf iets aantikken.
- Bij de genres is het logischer om 70s etc en types genres te scheiden. (Er moet ook nog een overslaan knop toegevoegd worden)
- Is het niet slimmer om een foto van een artiest te laten zien. Is het beeld van de album sterk genoeg t.o.v de artiest zelf als je dit hebt toegevoegd aan herinnering?
- Wat doe je als er meerdere herinneringen zijn met dezelfde artiest? Kijk bijvoorbeeld qua vormgeving hoe je dit kan onderscheiden. Misschien iets met kleur, groen is positief en rood is negatief.
- Welke emoji’s ga je laten zien? Misschien kunnen de emoji’s langs de rand. Je kan ook wat anders doen dan de tussenstap van de tooltip > dat je het direct in de detailpagina ziet. Denk aan conversational UI of een soort datavisualisatie.
- Maak het overzichtsscherm met herinneringen simpeler.
- Hoe kan je nog makkelijker laten zien wat de impact van het nummer is geweest?
- Emoji’s kan je ook als input gebruiken en kleur als feedback in een gradient. Onderzoek het kleurenstuk in relatie met emoji’s. Wat is het kleurenspectrum? Wat gebeurt er?
- Qua UI kan je misschien meer contrast geven. Met een dark theme? Hoe krijg je kleur en functioneel begrijpelijk?
- Laat voor volgende week even een overzicht zien aan Rebecca: wat is de flow? wat hebben jullie gedaan?