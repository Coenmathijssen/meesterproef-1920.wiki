**8 - 12 juni**

# 1. Bug oplossen Spotify Web Player SDK
In de Spotify web player was een bug aanwezig, waardoor nummers over elkaar heen worden afgespeeld. Dus als je een nummer aan het luisteren bent en je klikt een andere aan, dan spelen ze beide af in plaats van de eerste die stopt en de tweede die afspeelt. Na lang pielen zijn we erachter gekomen dat we de web player net iets anders moesten schrijven. Dikke credits naar Thomas en Kris (van de minor) die hierbij hebben geholpen om er uiteindelijk achter te komen wat het was. Wat er eerst gebeurde is dat bij elk nummer een nieuwe player werd aangemaakt, in plaats van een nummer dat wordt afgespeeld in één player die is aangemaakt. Hier waren we aardig wat tijd mee kwijt, maar zulke dingen gebeuren.

# 2. Liked songs
In week 4 kwam ik er pas achter dat ik helemaal was vergeten ook nog lijsten op te halen van de gebruiker en in het overzicht te tonen. Hier moest ik dus nog even een functie voor schrijven.

## 2.1 Liked songs ophalen
Eigenlijk is het principe hierbij weer exact hetzelfde. De eerste 50 liked songs van de gebruiker worden opgehaald via een XML HTTP request en worden geïnjecteerd in de html. Hierbij wordt de injectSpotifyData functie herbruikt. 

```javascript
// a function to fetch liked songs
function getLikedSongs () {
    const ACCESS_TOKEN = getCookie('ACCESS_TOKEN');

    const xhr = new XMLHttpRequest();
    const cors = 'https://cors-anywhere.herokuapp.com/';
  
    xhr.open('GET', `${cors}https://api.spotify.com/v1/me/tracks?limit=50`, true);
    xhr.setRequestHeader('Accept', 'application/json');
    xhr.setRequestHeader('Content-Type', 'application/json');
    xhr.setRequestHeader('Authorization', `Bearer ${ACCESS_TOKEN}`);
    xhr.send();

    xhr.responseType = 'json';

    xhr.onload = () => {
        const responseObject = xhr.response;
        let data = cleanSpotifyLikedSongs(responseObject.items);
        injectAlbumCovers(data);

        const playlist = document.getElementById('playlist-large');
        if (playlist) {
            injectSpotifyData(data, playlist, 50, '<h1>Jouw favoriete nummers</h1>');
        }
    };
}

// Will seperate later - Coen
function injectAlbumCovers (data) {
    const albums = document.getElementsByClassName('albums')[0];

    // Clear results
    if (albums) {
        albums.innerHTML = '';

        // Insert the first 5 album covers
        for (let i = 0; i < 5; i++) {
            let img = document.createElement('img');
            img.src = data[i].imageSmall;
            img.alt = 'album cover from a song of your liked songs';
            albums.appendChild(img);
        }
    }
}

getLikedSongs();
```

Ook moet ik deze data weer even opschonen. Deze heeft weer een net iets andere structuur dan wanneer je zoekt op nummer. De eerder geschreven functie kan ik helaas dus niet hergebruiken. 

## 2.2 Liked songs data opschonen en injecteren
```javascript
function cleanSpotifyLikedSongs (data) {
    const cleanedData = data.map(item => {
        const track = item.track;
    
        return {
            'name': track.name,
            'artists': track.artists.map(artist => artist.name),
            'id': track.id,
            'imageSmall': track.album.images.length > 0 ? track.album.images[1].url : null,
            'imageLarge': track.album.images.length > 0 ? track.album.images[0].url : null,
        };
    });

    return cleanedData;
}
```

Vervolgens worden de eerste 5 album covers in het overzichtsscherm geïnjecteerd en de Spotify nummers met de functionele injectSpotifyData in een lijst. Zo kan de gebruiker ook makkelijk bij nummers die hij/zij heeft gefavoriet, in plaats van alles elke keer op te moeten zoeken.

# 3. Muziekspeler
De muziek wordt nu wel afgespeeld als je erop klikt, alleen nu is het ook nog zaak dat er een mooie muziekspeler verschijnt, waarbij je ook het nummer kan pauzeren en de speler groter kan maken. Ook moeten we ervoor zorgen dat de muziekspeler groter wordt als je erop klikt, zodat je het vanuit daar kan koppelen aan een herinnering. 

## 3.1 Muziekspeler klein 
Wanneer je op een nummer klikt (die zijn geïnjecteerd in de html), wordt dat gehele html gecloned en doorgegeven aan de showPlayerSmall functie. Deze laat de muziekspeler verschijnen door de `visibility: hidden` weg te halen. Vervolgens wordt eerst deze speler leeg gehaald (voor het geval er een ander nummer aan het spelen was). Daarna wordt het nieuwe geclonede HTML element geappend aan de muziekspeler. Ook wordt het afspeel icoon veranderd in een pauze knop (omdat het nummer meteen afspeelt als je erop klikt).

```javascript
function showPlayerSmall(song) {
    // Make player visible
    musicPlayer.classList.add('visible');
    // Remove id for showing only the nav and add id for showing nav + music player
    mainContainer[0].removeAttribute('id');
    mainContainer[0].setAttribute('id', 'navigation-state--all');
    // Clear player and add song in it
    songInformation.innerHTML = '';
    songInformation.append(song);
    // Set icon to pause, because song is playing
    let control = controls.children;
    control = control[0];
    control.src = '/pause_icon.svg';
    playState = false;
}
```

## 3.2 Pause/play toggle
Ik heb een playState waarde die veranderd van false naar true. Als de player op pauze staat veranderd het naar false, en als het wel afspeelt is het true. Dit gebruik ik om het afspeel icoon ook te togglen. Nu werkt het pauzeren / afspelen ook!

```javascript
// Toggle pause play on click on controls
const controls = document.getElementsByClassName('controls')[0];
if (controls) {
    controls.addEventListener('click', togglePausePlay);
}
let playState = false;
function togglePausePlay() {
    // Get control img element
    let control = controls.children;
    control = control[0];
    // Toggle player
    player.togglePlay();
    // Toggle pause / play image
    const pause = '/pause_icon.svg';
    const play = '/play_icon.svg';
    if (playState === false) {
        control.src = play;
        playState = true;
    } else {
        control.src = pause;
        playState = false;
    }
}
```

## Speler vergroten on click
Wanneer er op de speler wordt geklikt (dus niet op het pause/play icoon), dan vergroot de speler. Dit is binnen javascript slechts een class die wordt toegevoegd / weggehaald. Voor de rest is het css die dit oppakt. Ook verschijnt dan de knop waarbij je het nummer kan opslaan.

```javascript
// Toggle visibility of favorite songs
const playlistLarge = document.getElementsByClassName('playlist-large')[0];
const playListSmall = document.getElementById('playlist-small');
if (playListSmall) {
    playListSmall.addEventListener('click', showPlaylist);
}
function showPlaylist() {
    playlistLarge.classList.add('visible');
}
const backOverview = document.getElementById('back-overview');
if (backOverview) {
    backOverview.addEventListener('click', hidePlaylist);
}
function hidePlaylist() {
    playlistLarge.classList.remove('visible');
}
```

# 4. Opzetten database
Voor het opslaan en de management van data maken we gebruik van Mongodb: een niet-relationele database. Zo houden we onze data gestructureerd en breekt de webapp niet wanneer de server uitvalt. Voor Mongodb gebruiken we Mongoose om het werkbaar te maken binnen onze code. Deze week heb ik nog de absolute basis van de database opgezet. Ik heb mongoose geïnstalleerd, een account aangemaakt en gezorgd dat er een connectie is. Nu is het nog zaak om volgende (de laatste alweer!) week de database helemaal functioneel te maken.

Voor mongoose heb je een URI nodig die uniek is voor je database. Hier zitten ook het gebruikersnaam en wachtwoord in, dus dit mag absoluut niet hard coded erin staan. Dit staat daarom in de dotenv file. De mongoose werkt asynchroon, waardoor je callbacks voorbij gaat zien komen.

```javascript
// Mongoose setup
mongoose.connect(process.env.MONGODB_URI || 'mongodb://localhost/rtw_database', {
    useNewUrlParser: true,
    useUnifiedTopology: true,
    useCreateIndex: true
}).catch(err => console.log(err));

mongoose.connection.on('connected', () => {
    console.log('mongoose is connected');
});
```

# 5. Code reviews
**Vraag:** hoe onveilig is het om tokens op te slaan in een cookie? 

**Antwoord van Janno**: Dit is best wel onveilig en raadt hij af om te doen. Deze Spotify tokens zijn best wel gevoelig namelijk. Als je niet toekomt aan een database, kan je heel mooi JSON Web Tokens gebruiken. Dit is een veilige manier om informatie op een toegankelijke manier op te slaan, aangezien het encrypted is en een verificatie vereist om te ontsleutelen. Op de site staat dit (en veel meer erover):

JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.

Although JWTs can be encrypted to also provide secrecy between parties, we will focus on signed tokens. Signed tokens can verify the integrity of the claims contained within it, while encrypted tokens hide those claims from other parties. When tokens are signed using public/private key pairs, the signature also certifies that only the party holding the private key is the one that signed it.

# 6. Design reviews
Ik zat op dit helemaal in de code en had de verkeerde tijd voor de design review in mijn hoofd. Deze heb ik deze week dus helaas gemist.

# 7. Gesprek met de opdrachtgever
Martijn:

- Scherm “Welke verzorger meld zich aan”: is dit scherm nodig? Meestal wordt een gebruikerskeuze aangeboden op gedeelde apparaten (zoals een tv bij Netflix), maar op een telefoon hoef je alleen je eigen account te zien.
- Artiesten toevoegen: dit zouden we ook kunnen skippen en baseren op favoriet gemaakte nummer. Dan begin je met een minder goed geprefilled profiel, maar heb je ook een lagere drempel bij account creatie
- Andere verzorgers: flow nog niet uitgewerkt denk ik? Mag ook weg hoor, valt buiten scope lijkt me
- Scherm “Herinnering toevoegen 1”: hier zou de optie “voeg huidige nummer toe” wellicht ook handig zijn? En “muziekstream” is misschien wat tricky qua copy, ik weet niet of iedereen dat snapt. Kunnen we ook bijvoorbeeld “Zoek een nummer” noemen.
- Scherm “Spotify - Zoek muziek”: ik denk dat alleen covers niet genoeg zijn hier, naam van track & artiest moeten we denk ik ook tonen (zoals bij scherm “Favorieten”)
- Scherm “Herinnering toevoegen - Gevoel”: gingen jullie nog kijken naar dubbele input? Arousal & valence principe waar Rebecca het over had, kan bijv in een kwadrant, of met 2 sliders?
- Scherm “Herinnering toevoegen - Verzorgers”: ik denk dat deze omwille van tijd / haalbaarheid voor nu achterwege gelaten kan worden
- Algemeen mbt copy: ik vind de verzorger aanspreken met je/jij prettiger dan “u”. Wat vindt u? ;-)

Marnix:

- Wat betreft tekstballonnen: zou ik niet doen, de typografie en opbouw van tekst maakt het duidelijk genoeg dat het om een gesprek gaat.
- Schermen met buttons zonder drop shadow werken beter, frisser.
- Over typografie: ik vind de schermen nog iets te klinisch. Mag iets persoonlijker en warmer. Dat zou ik doen door de vragen/feedback van Glory Days icm een ander lettertype te gebruiken. Een schreeflettertype komt een stuk vriendelijker over.
- Het google lettertype source serif pro werkt erg goed en is fijn in combinatie met zijn schreefloze broertje, source sans pro die jullie in de andere elementen kunnen gebruiken, zoals knoppen, menu etc, Zie schetsje https://www.typewolf.com/site-of-the-day/fonts/source-serif-pro https://www.typewolf.com/site-of-the-day/fonts/source-sans-pro
- De kleur van deze teksten zou ik ook aanpassen. Is nu koudgrijs. Als jullie een donkerder grijs nemen met een heel klein beetje groen (van de knoppen) erin, dan wordt alles mooi bij elkaar getrokken. Hier een snel schetsje + kleurenpalet.
- Tone of voice in de teksten: zie Glory Days als een ‘vriend’ die helpt om patient en verzorger meer samen te brengen. Dat. Betekent dat de teksten vriendelijk en direct mogen zijn. Dus ‘Hallo’ ipv ‘welkom’, ‘je’ ipv ‘u’ etc.
- Ps let op spelfouten ‘..die je verzorgt’ (t), ‘..welke verzorger meldt zich aan..’ (Dt) etc

Marnix stuurde ons ook een schets met kleuren en lettertype die hij zou gebruiken. Ik had in mijn ontwerp ook een serif letterype gebruikt maar het team vond sans-serif sprekender. Het was fijn om duidelijk te hebben wat de opdrachtgever graag wil.
