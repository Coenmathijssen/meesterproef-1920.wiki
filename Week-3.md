**1 juni t/m 5 juni**

# 1. ESLint
De week begon wat stroef door problemen met de ESLint configuratie. We kregen vrij veel errors die nergens voor nodig zijn. Bijvoorbeeld dat je bij SCSS niet mag nesten als je een id gebruikt, of niet verder dan 4 lagen diep mag nesten. Hierdoor waren we langer bezig met het oplossen van onhandige foutjes dan met het coderen zelf. Hier hebben we als groep overleg over gevoerd en besloten om een paar restricties weg te halen, waardoor de linter meer vergevingsgezind is. Voor mij waren de afgesproken code regels sowieso even wennen. Ik ben namelijk helemaal eraan gewend om geen ';' te gebruiken, aangezien dit in veel gevallen overbodig is. Ook maak ik gebruik van tabs met 2 spacings, terwijl de rest altijd 4 gebruikt. Na een tijdje was ik hier desondanks weer helemaal aan gewend.

# 2. Spotify Web Player SDK
Via sockets hadden we het afspelen van nummers ondervangen. Hierbij ontstond het nadelige effect dat het daadwerkelijke afspelen van nummers via de Spotify app gebeurde. Samengevat: de gebruiker klikt via de website op een nummer. Dit nummer wordt via een socket naar de server gestuurd en vervolgens wordt het met behulp van de Spotify API afgespeeld in de Spotify app. Het nadeel hierbij is dus dat als je de app niet geopend hebt, dat je een foutmelding krijgt en het afspelen niet werkt. Dit maakt de webapp onnodig complex en was niet naar tevredenheid van de opdrachtgevers.

Daarom ben ik gaan googlen en kwam ik op een beta-release van de [Spotify Web Player SDK](https://developer.spotify.com/documentation/web-playback-sdk/quick-start/). De Spotify Web SDK is een beta versie van een client-side Javascript library van Spotify. Met de library kan je een Spotify Player creëren in de browser. Hiermee kan je nummers afspelen, zonder dat Spotify geopend hoeft te zijn. Dit is eigenlijk precies hetzelfde principe als de http://open.spotify.com/ website, waarbij je nummers in de browser kan afspelen. Hiervoor heb je de uit de OAuth verkregen ACCESS_TOKEN nodig. Wanneer de webplayer is geïnitialiseerd, kun je nummers afspelen door de song id mee te geven. Met de speler kun je afspelen, en local playback (pauzeren, volgende, etc.) controleren. Ideaal voor ons dus! Het kostte behoorlijk wat moeite om alles werkend te krijgen, maar het is gelukt.

Belangrijk om hier bij te vertellen is dat het dus client side is. Dit zorgt er dus ook voor dat de nummers client side moeten kunnen verschijnen. Hierdoor ontstond een probleem wat inmiddels is aangevlogen in de code reviews. Hierover vertel ik straks meer. 

In de html staat een tag die de SpotifyWebPlayback bevat. Dit hebben we nodig om de Spotify Web Player te initiëren. Vervolgens heb ik een functie geschreven waarbij een Spotify player wordt aangemaakt als het player script is geladen. Ook hierbij heb je weer een ACCESS_TOKEN nodig, die ik wederom uit de cookies haal. Voor het halen van de cookie heb ik een functie geschreven:

```javascript
function getCookie(name) {
    const value = `; ${document.cookie}`;
    const parts = value.split(`; ${name}=`);
    if (parts.length === 2) return parts.pop().split(';').shift();
}
```

Met deze ACCESS_TOKEN kunnen we de web player initiëren. Wat hier eigenlijk gebeurt, is dat er een iFrame wordt aangemaakt. Dit is een soort mini Spotify applicatie die nu vanuit Spotify, maar óp de website draait. 

```javascript
let player = null;
let deviceId = null;

window.onSpotifyWebPlaybackSDKReady = () => {
    const ACCESS_TOKEN = getCookie('ACCESS_TOKEN');

    player = new Spotify.Player({
        name: 'Glory Days Web Player',
        getOAuthToken: callback => {
            callback(ACCESS_TOKEN);
        },
        volume: 0.4
    });

    player.on('ready', ({ device_id }) => {
        console.log('spotify web playback ready with id: ', device_id);
        deviceId = device_id;
    });

    player.on('initialization_error', e => console.error(e));
    player.on('authentication_error', e => console.error(e));
    player.on('account_error', e => console.error(e));
    player.on('playback_error', e => console.error(e));

    player.connect();
};
```

Nu is het mogelijk om met deze player een nummer af te spelen. Hier heb ik twee dingen voor nodig: de song id (die we hadden opgeschoond uit de data) en de device_id. De device_id wordt actief als de web player is geïnitieerd. Natuurlijk heb je hierbij ook weer een token nodig om te verifiëren dat jij het bent. 

```javascript
function playSong(song, device_id) {
    // Called when connected to the player created beforehand successfully

    const play = ({
        spotify_uri,
        playerInstance: {
            _options: {
                getOAuthToken,
                id
            }
        }
    }) => {
        getOAuthToken(token => {
            fetch(`https://api.spotify.com/v1/me/player/play?device_id=${id}`, {
                method: 'PUT',
                body: JSON.stringify({ uris: [spotify_uri] }),
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${token}`
                },
            });
        });
    };

    play({
        playerInstance: player,
        spotify_uri: `spotify:track:${song}`,
    });
}
```

Tot zover de web player! Er is alleen één nadeel aan het licht gekomen: deze webplayer werkt niet op IOS (suprise, suprise...). Maar dat komt eigenlijk ook weer heel goed uit. We kunnen nu namelijk onze oude techniek gebruiken als fallback voor IOS. Dan hebben we het beste van twee werelden.

# 3. Probleem: van server side naar client side (opgelost met code review)
Alleen liep ik nu tegen een probleem aan. De web player is client side. Om een nummer af te spelen, moet ik dus een client side functie laten afvuren. Echter worden nummers nu server side gefetched. Hoe krijgen we die nummers nou in de HTML vanuit de server, zodat we via die HTML het nummer kunnen laten afspelen via de client side functie `playSong`. Joost kwam met de oplossing. Namelijk dat het overbodig is om nu überhaupt sockets te gebruiken. Daarnaast is daar ook een probleem bij. Wanneer je namelijk een nummer via een socket in de html aanmaakt, wordt deze nog niet erkend in de DOM. Daar kan je dus geen eventListener of iets op zetten. Dit is natuurlijk wel nodig om het nummer af te spelen. Daarom kwam Joost met de suggestie om het hele vinden van een nummer ook gewoon client side uit te voeren. En dat dan niet met een fetch, maar  met een ouderwetse XML HTTP request. Vervolgens kan je die data gaan appenden aan de HTML, zodat je er client side mee kan interacteren. Ideaal dus. Ik had voorheen nog nooit een XML HTTP request gebruikt, dus dit was samen met Simone even puzzelen.

## 3.1 Omschrijven naar een POST request.
Voordat we aan de slag konden met een XML HTTP request, moeten we eerst even zorgen dat we het nummer goed binnen kunnen halen zonder dat de pagina refreshed (we willen immers dat alles op een single page gebeurd). Dus hebben we in onze HTML een input veld met een zoek icoon:

```html
<div class="search">
    <input type="text" placeholder="Zoek naar een Spotify nummer" id="input_song">
    <img src="/search_icon.svg" alt="search icon" id="submit_song">
</div>

Vervolgens vangen we dit af met client side javascript

```javascript
// Event listener to search for Spotify songs
const songSubmit = document.getElementById('submit_song');
const songInput = document.getElementById('input_song');

if (songSubmit && songInput) {
    songSubmit.addEventListener('click', () => {
        searchXML(songInput.value);
    });
}
```

## 3.2 XML HTTP request
Nu hebben we de waarde van wat iemand heeft ingevoerd in onze client side javascript. Nu zijn we helemaal ready om een XML HTTP request uit te voeren waarbij de data wordt opgehaald bij de zoekterm. De juiste headers (waaronder de ACCESS_TOKEN) worden weer meegestuurd en voila, de data wordt terug gegeven:

```javascript
// Search for Spotify songs
function searchXML(song) {
    const ACCESS_TOKEN = getCookie('ACCESS_TOKEN');

    const xhr = new XMLHttpRequest();
    const cors = 'https://cors-anywhere.herokuapp.com/';
    xhr.open('GET', `${cors}https://api.spotify.com/v1/search?q=${song}&type=track,artist`, true);
    xhr.setRequestHeader('Accept', 'application/json');
    xhr.setRequestHeader('Content-Type', 'application/json');
    xhr.setRequestHeader('Authorization', `Bearer ${ACCESS_TOKEN}`);
    xhr.send();

    xhr.responseType = 'json';

    xhr.onload = () => {
        const responseObject = xhr.response;
        const data = cleanData(responseObject);

        const results = document.getElementsByClassName('results')[0];
        injectSpotifyData(data.tracks, results, 3, '<h1>Bedoelde je één van deze nummers?</h1>');
    };
}
```

## 3.3 Injecteren van Spotify data
Vervolgens wordt de data weer schoongemaakt met de data clean functie zoals eerder benoemd. Nu is het zaak om deze data nog te injecteren in de HTML, zodat we het ook daadwerkelijk kunnen gaan afspelen. Hier heb ik een functie geschreven. Deze heb ik vervolgens ook om geschreven zodat het op meer punten in de applicatie toepasbaar is. Wat je moet meegeven is de data, de locatie waar het geïnjecteerd moet worden, hoeveel van de data geïnjecteerd moet worden (length), en de titel die erboven moet verschijnen. Als je geen titel meegeeft, verschijnt er ook geen titel. Binnen elk nummer maak ik meteen een functie aan waarbij het nummer af wordt gespeeld. Zo is de cirkel rond en werkt het zoeken en afspelen van Spotify nummers als een geheel!

```javascript
function injectSpotifyData(data, location, length, title = '') {
    // Clear results
    location.innerHTML = title;

    // Insert results
    for (let i = 0; i < length; i++) {
        // Create an info container element
        const info = document.createElement('div');

        info.innerHTML = 
            `<img src="${data[i].imageSmall}" alt="album cover">
             <div class="song-information">
                <p>${data[i].name}</p>
                <p>${data[i].artists}</p>
             </div>`;

        // Set id of div to song id and add class 'song' to every div
        info.id = data[i].id;
        info.className = 'song';

        // Push divs to given location 
        location.appendChild(info);
    }

    // Add event listener to play song
    const songs = document.getElementsByClassName('song');
    let songsArray = Array.from(songs);

    if (songsArray.length > 0) {
        songsArray.forEach(song => {
            song.addEventListener('click', songCallback);
        });
    }

    function songCallback(e) {
        playSong(this.id);

        // Clone object and show in player
        const song = this.cloneNode(true);
        showPlayerSmall(song);
    }
}
``` 

# 4. Maken van een digitaal design
We waren het er als groep over eens dat het huidige digitale prototype nog wat steriel en karakterloos was. Het voldeed niet aan de CMD-kwaliteit. Om dit te tackelen hebben we besloten om dezelfde techniek te gebruiken als de vorige keer. Namelijk: iedereen maakt een aantal digitale designs van belangrijke schermen. Vervolgens vergelijken we deze met elkaar en kiezen we de beste uit. Ik kwam met het volgende design:

<img src="https://lh5.googleusercontent.com/R0Zm8CmfnM1TTuSsKG6tPNHfRF5DI-OWIYxKtizaJdtXJUeOQWx_jDRuknOdy1JWrTckgDE6qUpNuOCAiuXasw0v2aYFLCwNDHMRxoV0AWl123Z-PIxKavs_kjyiwgwMgNBoZ1A" alt="digital designs" />

Mijn doel bij deze digitale ontwerpen was om het heel erg laagdrempelig en conversational te houden. Alles komt dus als een spraakballonetje in de applicatie. Daarnaast is het heel erg clean en zijn de belangrijke woorden gehighlight met een groene kleur. Zo begrijpen én mensen die niet zo begaan zijn met techniek het goed (want er staat veel uitleggende tekst), maar kunnen wat meer technisch begaafde mensen ook al uit de voeten met de groen gekleurde teksten. Uiteindelijk is een groot deel van het idee in het daadwerkelijke prototype beland. We hebben dit gecombineerd met het beste werk van mijn teamgenoten.

# 5. Code review
**Vraag**: Is het handig om in onze situatie sockets te gebruiken?

**Antwoord Joost**: Het is overbodig voor ons om sockets te gebruiken. Daarnaast is daar ook een probleem bij. Wanneer je namelijk een nummer via een socket in de html aanmaakt, wordt deze nog niet erkend in de DOM. Daar kan je dus geen eventListener of iets op zetten. Dit is natuurlijk wel nodig om het nummer af te spelen. Daarom kwam Joost met de suggestie om het hele vinden van een nummer ook gewoon client side uit te voeren. En dat dan niet met een fetch, maar met een ouderwetse XML HTTP request. 

# 6. Design review
Voor de design review van vandaag had ik niet een specifieke vraag. Ik ben tot nu toe ook nog niet zoveel met design en UX bezig geweest. We hebben gesproken over algemene feedback en ik heb geluisterd naar de andere vragen.

# 7. Gesprek met de opdrachtgever
Op vrijdagochtend hebben we weer feedback gekregen van onze opdrachtgever. Deze keer was Rebecca er ook bij, dus zijn we nog even door de flow van ons ontwerp gegaan. Dit is de feedback die we hebben gekregen:

- Pas de teksten nog even aan in de conversational UI.
- Om stemming weer te geven doe je meestal tweedimensionaal: je kiest zegmaar twee kanten: van verdrietig of van blij. Van moe van energievol. Van negatief naar positief.
- Het idee van Coen met de sliders doet Rebecca ook. Let er op dat je de emoties van de patiënt bepaalt, niet van de muziek. Je kan ook emoties herkennen bij patiënten. Je wilt eigenlijk dat de emoties steeds positiever worden. * Misschien kan je labels aan de emoties toevoegen (als het complex is). Je kan dingen optioneel maken en bijvoorbeeld de negatieve positieve slider minimaal maken. Je kan misschien ook dingen toevoegen bij de steekwoorden.
- Het meten van de emoji’s kan een voorspellend systeem worden. Dit is meer interessant voor een onderzoeker, maar technisch niet helemaal haalbaar binnen de tijd.
- De steekwoorden kan je ook al toevoegen dat het al in bolletjes staat. Als je die twee dimensies hebt, dan kan je bij de herinnering alleen maar 1 emoji laten zien. (Als een gemiddelde).
- Marnix heeft nog een voorbeeld app die goed visueel werkt: het is kwalitatief vormgegeven.
- Je kan bij het scherm met herinneringen ook alleen de eerste zin laten zien, en dan als de user erop klikt dan schuift het uit. Dit scherm kan je volgens Marnix ook verdelen in gradaties (kleurtype interactie) op basis van de herinnering. Wat laat je zien? Tekst of visuele weergave?
- We moeten opletten dat we niet te veel details / features toevoegen. Het herinneringen scherm is wel overzichtelijk. Je kan ook het core affect (zie plaatje Rebecca) gebruiken om het minder complex te maken.
- Bekijk de Mood Notes App als voorbeeld van Marnix.
- Focus voor nu even op de kern van de applicatie. Derest is een tijdskwestie.
- Tip van Marnix: maak twee of drie versies van een scherm om een design te ontwerpen. Het is handig om te kijken wat er wel of niet werkt. Welke lettertype is het meest leesbaar? Leg wat opties naast elkaar en laat het volgende week zien.
- Bekijk het ontwerp van de app Ada? Conversational UI > bekijk het moodboard.

Daarnaast had Marnix zelf ook nog wat belangrijke punten genoteerd:

- Focus : wat ons betreft is het het belangrijkst de essentie van Glory Days goed te krijgen: het koppelen van emoties, energie en herinneringen aan persoonlijke muziek.
- Waarin een heldere (simpele()gebruikservaring het belangrijkst is. Nice to haves kunnen kunnen jullie weglaten, scheelt tijd. Dus voor nu geen extra functionlaliteiten toevoegen zoals audio, movies, extra foto’s etc
- Effect op de patient: we hebben vandaag een extra dimensie toegevoegd aan het in kaart brengen wat een muzieknummer met de patient doet: energie (opgewonden - rustig). Bekijk hoe we deze laag kunnen verwerken.
- Als voorbeeld heb ik Moodnotes gegeven, waarin je op een simpele en speelse manier je mood kan vastleggen: https://www.youtube.com/watch?v=JMGByLpbj0c En denk alvast na hoe gemoedstoestanden als jaloezie er (later) ook aan gekoppeld zouden kunnen worden.
- Vormgeving: neem een paar schermen en speel met vlakverdeling, kleur, typografie en grafische elementen. De opzet van Ada (zie Moodboard) vind ik een goed voorbeeld hoe het ‘gesprek’ fijn is vormgegeven. De kleur groen icm met 1 of 2 andere kleuren lijkt me een logische.
- Ter inspiratie: https://www.smashingmagazine.com/2017/01/underestimated-power-color-mobile-app-design/ Als jullie de schetsjes tussendoor kunnen delen, kunnen we samen een richting kiezen (kernwoorden: transparant, vriendelijk, gezond)
- Uit meet vorige week: speel met kleur/verloop icm beeld van artiest
- We zijn erg benieuwd naar de Spotify-integratie. Tof dat we het hele platform kunnen negeren
- Denken jullie zelf na hoe jullie de komende 2 weken invullen? We kunnen ons voorstellen dat nog ff flink aanpakken wordt. Het vaststellen van sub-deadlines/deliverables kan helpen om de eindstreep halen.