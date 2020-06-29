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