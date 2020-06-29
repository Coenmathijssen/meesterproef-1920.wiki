**15 juni t/m 19 juni**

De laatste week alweer! Er zijn nog wel een behoorlijk aantal dingen die aangepakt moeten worden. Maar ik heb er alle vertrouwen in dat het goed gaat komen.

# 1. Standup met Joost
Het is de laatste week, vrijdag zijn de eindpresentaties. Wat is het plan nu, wat zijn de eindstappen? Werk met het projectbord om te bedenken wat er nog moet gebeuren en om in de gaten te houden of alles is afgevinkt.

In de Design rationale staat o.a.:
- Overdracht
- Conventies
- Afspraken
- Samenwerking
- Werk de demo zo goed mogelijk uit. Denk aan uitlijnen, flow, kleine design dingetjes. Dit tov de functionaliteit.

Dit is nog een leuk animatie effect op de scroll-snap:

[Scroll snap - intersection observer api](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
https://codepen.io/joostf/pen/qJmWzb

# 2. Database - data opslaan (vervolg)
Vorige week heb ik ervoor gezorgd dat er een connectie is met mongodb. We maken daarbij gebruik van Mongo Atlas, een online omgeving waarbij iedereen de database kan bereiken. Dit is handig, aangezien er meer mensen in de database moeten kunnen. 

## 2.1 Mongoose schema / data model
Mongoose heeft een schema nodig, zodat Mongodb wat voor data in de database terecht komt. Door dit vaste patroon is het veiliger en meer solide. Dit voorkomt daarnaast dat data van structuur veranderd en daardoor corrupt raakt. Het schema heb ik in twee delen opgedeeld. Aan de ene kant heb je een account schema. Hier komt alle data in met betrekking tot een account. Daarnaast heb ik een schema bedacht voor alle herinneringen die je opslaat. Deze komen dus in twee verschillende 'clusters' in de database. Mongodb wil daarnaast weten wat voor data het kan verwachten. Dus is het een array, getal, string of object? Uiteindelijk kwam ik op het volgende schema uit. Belangrijk om te vermelden dat alles met betrekking tot de database server side is. 

```javascript
const mongoose = require('mongoose');

// Mongoose schema
const Schema = mongoose.Schema;

const account = new Schema({
    name: String,
    email: String,
    password: String,
    age: Number,
    country: String,
    photo: String,
    genres: {
        type: Array,
        default: []
    },
    ages: {
        type: Array,
        default: []
    },
    artists: {
        type: Array,
        default: []
    },
    spotifyRefreshToken: String,
    spotifyAccessToken: String,
    careTakers: {
        type: Array,
        default: []
    }
});

const memory = new Schema({
    memoryId: String,
    song: {
        type: Array,
        default: []
    },
    emotion: String,
    energy: String, 
    description: {
        type: Array,
        default: []
    },
    title: {
        type: Array,
        default: []
    },
    keywords: {
        type: Array,
        default: []
    },
    media: {
        type: Array,
        default: []
    }
});

// // Model
const Account = mongoose.model('Account', account);
const Memory = mongoose.model('Memory', memory);

module.exports = { Account, Memory };
```

## 2.2 Foto's lokaal opslaan met Multer
Voordat ik kan beginnen met het opslaan van herinneringen, moet ik er eerst voor zorgen dat foto's juist lokaal worden opgeslagen. Hiervoor gebruik ik Multer. Dit is een npm package die foto's kan omzetten en kan bijschrijven op een lokaal apparaat. Via de documentatie heb ik de volgende code geschreven om bestanden op te slaan:

```javascript
const multer = require('multer');

// Multer setup
const storage = multer.diskStorage({
    destination: (req, res, cb) => {
        cb(null, './static/');
    },
    filename: (req, file, cb) => {
        cb(null, new Date().toISOString() + file.originalname);
    }
});

const upload = multer({ storage: storage });
```

Hierbij sla ik een bestand op met de exacte upload datum, gevolgd door de bestandsnaam. Hierdoor wordt uitgesloten dat er ooit bestanden met exact dezelfde naam wordt opgeslagen. Dan zou de app namelijk breken.

## 2.3 Een herinnering opslaan in de database
Nu de foto's ook succesvol worden opgeslagen, is het tijd om een herinnering op te slaan in de database. Dit doen we via een POST request. Alle inputs worden hierbij meegestuurd, zodat ik deze kan opslaan in de database. Al deze data is te bereiken via req.body.inputNaam. Bij een herinnering opslaan is het ook mogelijk dat er meerdere input velden zijn met dezelfde naam. Dan wordt het een array. Dit is zo bij de titel, description en keywords. Daarom check ik met een ternary statement of de array leeg is. Zo ja, dan sla ik `null` op. Anders de ingevoerde data. Wanneer je upload.single() meegeeft als parameter, is de data van de foto ook beschikbaar. Daarbij sla ik het type, de naam en de url op in de database. Daarnaast sla ik ook de data van het nummer op. Dit doe ik door de data van het nummer in onzichtbare input velden te zetten. Hierdoor heb ik deze data ook server side beschikbaar. Vervolgens sla ik het geheel op in de database met `newMemory.save()`. Nu is de data opgeslagen en begint het meer op een geheel te lijken.

```javascript
// Store data to database
app.post('/submit-memory', upload.single('image-upload'), (req, res) => {
    // Create new memory
    let memory = {
        memoryId: generateId(),
        title: req.body.title.length > 0 ? req.body.title.filter(text => text !== '') : null,
        description: req.body.description.length > 0 ? req.body.description.filter(desc => desc !== '') : null,
        keywords: req.body.keywords.length > 0 ? req.body.keywords.filter(keyword => keyword !== '') : null,
        media: [],
        song: {},
        emotion: req.body.emotion !== '' ? req.body.emotion : null,
        energy: req.body.energy !== '' ? req.body.energy : null
    };

    // Store media
    if (req.file) {
        const image = {
            type: 'image',
            name: req.file.filename,
            path: `/${req.file.filename}`
        };

        memory.media.push(image);
    }
    
    // Store song data
    memory.song.id = req.body.songId !== '' ? req.body.songId : null;
    memory.song.albumCover = req.body.songAlbumCover !== '' ? req.body.songAlbumCover : null;
    memory.song.name = req.body.songName !== '' ? req.body.songName : null;
    memory.song.artist = req.body.songArtist !== '' ? req.body.songArtist : null;

    // Save new user to database
    const newMemory = new Memory(memory);

    newMemory.save(err => {
        if (err) {
            console.log('save failed: ', err);
        } else {
            console.log('memory has been saved');
        }
    });

    res.redirect('/memories-overview');
});
```

# 3. Database - data tonen
Nu de data is opgeslagen is het tijd om de data ook daadwerkelijk te gaan tonen. Hierbij moeten twee dingen gebeuren. Als eerste moet ik alle data in een mooi overzicht tonen. Daarnaast moet elke herinnering een detail pagina krijgen wanneer je erop klikt. 

## 3.1 Herinnering overzicht
Wanneer het overzicht wordt bekeken (de gebruiker komt op '/memories-overview'), haal ik alle herinneringen op. Dit omdat ik bij `Memory.find({})` lege parameters meegeef, waardoor er geen criteria zijn en alles wordt teruggegeven. Alles van Mongoose is asynchroon. Daarom moet ik een `.then` gebruiken om de data beschikbaar te hebben. Vervolgens stuur ik deze data mee in de pagina. 

```javascript
app
  .get('/memories-overview', async (req, res) => {
        if (!req.cookies.REFRESH_TOKEN) {
            res.redirect('/login');
        } else {
            if (req.cookies.ACCESS_TOKEN) {
                Memory
                    .find({})
                    .then((data) => {
                        console.log('data ', data);
                        router.pageWithData(res, 'memories-overview', 'Herinneringen', data, revManifest);
                    })
                    .catch((err) => {
                        console.log('couldnt get memories from database', err);
                    });
                
            } else {
                getRefreshToken(req, res).then(() => {
                    Memory
                        .find({})
                        .then((data) => {
                            console.log('data ', data);
                            data = JSON.stringify(data);
                            router.pageWithData(res, 'memories-overview', 'Herinneringen', data, revManifest);
                        })
                        .catch((err) => {
                            console.log('couldnt get memories from database', err);
                        });
                });
            }
        }
    })
```

Omdat er nu daadwerkelijk data wordt meegegeven, moet ik het EJS bestand ook even omschrijven. Samengevat check ik of data bestaat en welke waarde het heeft. Naar aanleiding hiervan geef ik verschillende stijling mee.

```ejs
<section class="container-added-memories">
    <h1>Welke herinneringen wil je beluisteren?</h1>
    
    <% if (data) { %>
        <div class="container--memories new">
        <% data.forEach(item => {%>
            <% if (item.memoryId) { %>
            <a href="/<%=item.memoryId%>" class="container--memories-memory">
            <% } else { %>
                <a href="#" class="container--memories-memory">
            <% } %> 
                <% if (item.title) { %>
                    <h2><%=item.title%></h2>
                <% } %>
                <% if (item.media.length > 0) { %>
                    <img src=".<%=item.toJSON().media[0].path%>" alt="chosen memory image">
                <% } else if (item.song.length > 0) { %>
                    <img src="<%=item.toJSON().song[0].albumCover%>" alt="album cover">
                <% } else { %>
                    <img src="/placeholder.jpg" alt="placeholder image">
                <% } %>
                <% if (item.emotion) { %>
                    <% if (item.emotion === '5') { %>
                        <div class="overlay overlay--glory-green"></div>
                    <% } else if (item.emotion === '4') { %>
                        <div class="overlay overlay--glory-blue"></div>
                    <% } else if (item.emotion === '3') { %>
                        <div class="overlay overlay--glory-grey"></div>
                    <% } else if (item.emotion === '2') { %>
                        <div class="overlay overlay--glory-salmon"></div>
                    <% } else if (item.emotion === '1') { %>
                        <div class="overlay overlay--glory-red"></div>
                    <% } %>
                <% } else { %>
                    <div class="overlay overlay--glory-grey"></div>
                <% } %>
            </a>
        <% }) %>
        </div>
    <% } %>
     
    <a href="/add-memory" class="add-btn"><img src="plus.svg" alt="Add icon"></a>
</section>
```

## 3.2 Herinnering detail pagina's
Om detailpagina's te genereren heb je een id nodig. Met Express kun je namelijk `.get('/:id', async (req, res) => {...})` gebruiken, waarbij je detailpagina's kan tonen. Mongodb genereert bij elk item ook een id. Deze had ik hierbij dus gebruikt. Dit had ik allemaal perfect opgezet, alleen toen ging de webapp volledig stuk. Het inloggen via Spotify werkte opeens niet meer: de callback redirect bleef hangen. 

Na een paar verschrikkelijk frustrerende uren ben ik er eindelijk achter gekomen wat het probleem is. Wanneer je `.get(':id') gebruikt, denkt Express dus bij alle url's die je op de server niet afvangt, dat het wel een id moet zijn. En als je op Spotify inlogt en deze je terug verwijst naar de website, gaat dit via een hele lange url. Deze kent Express niet en dus denkt de server dat het wel een id moet zijn. Daarom wordt de ACCESS_TOKEN niet goed opgehaald en gaat het inloggen stuk.

Een oplossing hiervoor is om een id te gebruiken die alleen maar getallen bevat. Om vervolgens de `.get('/:id')` aan te passen met een regex, zodat alleen id's met getallen herkend worden. Een probleem hierbij is dat de id's van Mongodb uit getallen én nummers bestaan. Daarom heb ik alle items een custom id meegegeven. Hier heb ik een korte functie voor geschreven:

```javascript
// Generate random id
function generateId() {
    return Math.floor(Math.random() * 100000000000000000);
}
```

Nu kan ik de id route afvangen door als vereiste mee te geven dat het alleen maar nummers mogen zijn. De Spotify redirect maakt gebruik van getallen en nummers, waardoor de redirect weer goed gaat. Hiervoor heb ik een regex in de `.get` verwerkt:

```javascript
app.get('/:id(\\d+)/', async (req, res) => {...})
```

Nu werkt de app eindelijk weer en kan ik weer door met mijn leven. Voor de rest werkt het genereren van een detailpagina eigenlijk precies hetzelfde als de overzichtspagina. Het verschil is nu dat de ik wel echt zoek om een specifiek iets: namelijk op de genereerde id. Vandaar dat het nu `.findOne({memoryId: myId}) is. Vervolgens geef ik die data weer door aan het memory-details ejs bestand. Daarbij wordt er telkens een unieke url gegenereerd met de id.

```javascript
app
    .get('/:id(\\d+)/', async (req, res) => {
        let myId = req.params.id;

        if (!req.cookies.REFRESH_TOKEN) {
            res.redirect('/login');
            
        } else {
            if (req.cookies.ACCESS_TOKEN) {
                Memory
                    .findOne({memoryId: myId})
                    .then((data) => {
                        data = data.toJSON();
                        router.pageWithData(res, 'memory-details', 'Herinnering details', data, revManifest);
                    })
                    .catch((err) => {
                        console.log('couldnt get memories from database', err);
                    });
            } else {
                getRefreshToken(req, res).then(() => {
                    Memory
                        .findOne({memoryId: myId})
                        .then((data) => {
                            let dataNew = JSON.stringify(data);
                            router.pageWithData(res, 'memory-details', 'Herinnering details', data, revManifest);
                        })
                        .catch((err) => {
                            console.log('couldnt get memories from database', err);
                        });
                });
            }
        }
    });
```

Vervolgens moet ik ook de ejs van de detailpagina weer aanpassen. Dit is eigenlijk precies hetzelfde principe als hierboven, behalve dat het (visueel) juist krijgen van de sliders die Jennifer gemaakt had nog wel een dingetje. Uiteindelijk is dit ook gelukt met wat trial en error. 

```ejs
<header>
  <%- include('partials/head') %>
  <!-- <h1><%= title %></h1> -->
</header>

<section class="container container--details" id="navigation-state--nav-only">
    <div class="container--details-back">
        <a href="/memories-overview" class="back">Terug naar herinneringen</a>
    </div>
        <% if (data.title) { %>
            <h1><%=data.title%></h1>
        <% } %>
        <p>Toegevoegd door op <span class="date"> 15-05-2020</span></p>
        <% if (data.description) { %>
            <p><%=data.description%></p>
        <% } %>
        <% if (data.song) { %>
            <div class="song-information song-click" id="<%=data.song[0].id%>"> 
        <% } else { %>
            <div class="song-information"> 
        <% } %>
                <% if (data.media.length > 0) { %>
                    <img src=".<%=data.media[0].path%>" alt="chosen memory image" class="background-image">
                <% } else if (data.song.length > 0) { %>
                    <img src="<%=data.song[0].albumCover%>" alt="album cover" class="background-image">
                <% } %>
                <div class="overlay"></div>
                <p class="title"><%=data.song[0].name%></p>
                <p class="artist"><%=data.song[0].artist%></p>
                <img src="/play_icon_blue.svg" alt="play icon" class="play" id="play-btn">
            </div>
        
        <h2>Alex's ervaring van de herinnering</h2>

        <div class="sliders">
            <p>Emotie</p>
            <div class="slidecontainer">
                <input type="range" min="1" max="5" step="1" 
                <% if (data.emotion) { %>
                    <% if (data.emotion === '5') { %>
                        value="5"
                    <% } else if (data.emotion === '4') { %>
                        value="4"
                    <% } else if (data.emotion === '3') { %>
                        value="3"
                    <% } else if (data.emotion === '2') { %>
                        value="2"
                    <% } else if (data.emotion === '1') { %>
                        value="1"
                    <% } %>
                <% } else { %>
                   5 <% } %> class="slider-heart" id="range-heart" list="number">
                <svg class="heart" id="heart" data-name="heart" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 19.93 18.25">
                    <title>Heart (ranking the experience color)</title>
                    <path class="heart" id="heart-path"
                          d="M225.09,262.45a5.54,5.54,0,0,1,5.17-3.27,4.84,4.84,0,0,1,3,1.46,5.63,5.63,0,0,1,1.17,3.22c.19,3-3.51,7.8-9.59,12.33a50.54,50.54,0,0,1-5.81-5.65c-2.73-3.12-3.56-4.86-3.52-6.56a6,6,0,0,1,.45-2.09,5.23,5.23,0,0,1,2.23-2.51C220,258.49,223.05,259.58,225.09,262.45Z"
                          transform="translate(-214.95 -258.59)" />
                </svg>
                <p class="container-slider-value"><span class="value-heart" id="value-heart"></span><span
                            id="value-descr-heart">normaal</span></p>
            </div>
        
            <p>Energie</p>
            <div class="slidecontainer">
                <input type="range" min="1" max="5" step="1" 
                <% if (data.energy) { %>
                    <% if (data.energy === '5') { %>
                        value="5"
                    <% } else if (data.energy === '4') { %>
                        value="4"
                    <% } else if (data.energy === '3') { %>
                        value="3"
                    <% } else if (data.energy === '2') { %>
                        value="2"
                    <% } else if (data.energy === '1') { %>
                        value="1"
                    <% } %>
                <% } else { %>
                   5 <% } %> 
                class="slider-lightning" id="range-lightning"
                       list="number">
                <svg class="lightning" id="lightning" id="lightning" data-name="lightning" xmlns="http://www.w3.org/2000/svg"
                     viewBox="0 0 318.15 509.65">
                    <title>Lightning (ranking the experience color)</title>
                    <path id="lightning-path"
                          d="M413.62,197.41a10.67,10.67,0,0,0-9.28-5.41H264.61L288,13a10.73,10.73,0,0,0-19.66-7L98.45,303.75A10.67,10.67,0,0,0,107.53,320H245.18L226.61,499.26a10.73,10.73,0,0,0,19.76,6.56L413.5,208.15a10.67,10.67,0,0,0,.13-10.74Z"
                          transform="translate(-96.86 -1.16)" />
                </svg>
                <p class="container-slider-value"><span class="value-lightning" id="value-lightning"></span><span
                            id="value-descr-lightning">normaal</span></p>
            </div>
        </div>

        <div class="container-catchword">
            <h2>Steekwoorden </h2>
            <% if (data.title) { %>
                <% data.keywords.forEach(keyword => {%>
                    <span class="catchword"><%=keyword %></span>
                    <% }) %>
            <% } %>
        </div>

        <div class="container-btn">
            <a class="share-btn" id="share-btn"><img src="share.svg" alt="Share icon"></a>
            <a class="edit-btn"><img src="edit.svg" alt="Edit icon"></a>
        </div>
</section>

<%- include('partials/navigation-holder') %>
<%- include('partials/footer') %>
```

## 4. Stijling
Daarnaast heb ik ook de SCSS gedeeltelijk herschreven om het goed te laten werken met data die kan variëren. Ook heb ik in het herinnering overzicht de background-images veranderd naar images in de html, omdat je de data niet in de css kan krijgen. Hierdoor moest ik de css van de overzichtspagina lichtelijk herschrijven.

## 5. Voorbereiden presentaties
Na een flinke nacht doorhalen zijn eindelijk alle onderdelen gereed voor de presentaties. Marissa en ik hebben besloten om samen te presenteren, omdat wij daar niet veel moeite mee hebben en redelijk vertrouwen hebben in onze presentatie kwaliteiten. We hebben besproken dat Marissa de introductie, een diepere uitleg over de vertaling van de emoties en het slot op zich neemt. Ik laat middenin het prototype zien en onderbouw ondertussen onze keuzes. Dit is heel goed verlopen.