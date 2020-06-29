De laatste week alweer! Er zijn nog wel een behoorlijk aantal dingen die aangepakt moeten worden. Maar ik heb er alle vertrouwen in dat het goed gaat komen.

1. Standup met Joost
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

# 1. Database - data opslaan (vervolg)
Vorige week heb ik ervoor gezorgd dat er een connectie is met mongodb. We maken daarbij gebruik van Mongo Atlas, een online omgeving waarbij iedereen de database kan bereiken. Dit is handig, aangezien er meer mensen in de database moeten kunnen. 

# 1.1 Mongoose schema / data model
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

## 1.2 Foto's lokaal opslaan met Multer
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

## 1.3 Een herinnering opslaan in de database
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

# 2. Database - data tonen
Nu de data is opgeslagen is het tijd om de data ook daadwerkelijk te gaan tonen. Hierbij moeten twee dingen gebeuren. Als eerste moet ik alle data in een mooi overzicht tonen. Daarnaast moet elke herinnering een detail pagina krijgen wanneer je erop klikt. 

## 2.1 Herinnering overzicht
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