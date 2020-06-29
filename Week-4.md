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

