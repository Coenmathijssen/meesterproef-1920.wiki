**18 mei t/m 22 mei**

De eerste week bestond vooral uit het goed begrijpen van de opdracht, een duidelijke richting kiezen en onze weg naar voren goed uit te denken. Coderen kwam er nog niet aan te pas. Ondanks dat de leraren wel prefereerden dat we meteen aan de slag gingen met code, hebben we besloten om ons echt te gaan focussen op het concept goed uitwerken. Dit om te voorkomen dat we als een kip zonder kop door de weken heen gingen zonder duidelijke prioriteiten te hebben. 

Voordat we kunnen beginnen met mogelijke ontwerpen op papier te zetten en uit te werken, is het belangrijk dat we de opdracht écht goed begrijpen. Marnix en Martijn hadden al een sterk concept liggen, dus voor ons was het eerst taak om dat te begrijpen. Daarom hebben we een debriefing gemaakt van hun briefing. Omdat het zaak was dat we met z'n allen een diepe kennis hebben van het probleem en de oplossing, hebben we gezamenlijk in een Discord groep en met Google docs de volgende debriefing geschreven:

# 1. Debrief
## 1.1 Introductie opdracht
Wereldwijd zijn er zo’n 50 miljoen Alzheimer patiënten. Ook in Nederland is het veel voorkomend. De ziekte treft mensen van uiteenlopende leeftijden, maar vooral ouderen krijgen ermee te maken. Alzheimer zorgt ervoor dat de hersenen worden aangetast, waardoor de persoonlijkheid vervaagd en herinneringen verdwijnen. Helaas is er op dit moment nog geen geneesmiddel voor deze slopende ziekte.

Omdat de zoektocht naar een geneesmiddel tot nu toe nog geen succes heeft opgeleverd, hebben farmaceuten ervoor gekozen om alle energie te gaan steken in de preventie in plaats van het genezen.

Ondanks dat een medicijn ver weg is, kunnen we het verloop van de ziekte aangenamer maken met behulp van muziek. Onderzoek heeft namelijk aangetoond dat aan muziek gekoppelde herinneringen op een relatief ‘veilige’ plek in het menselijk brein worden opgeslagen. Het regelmatig beluisteren en beoefenen van muziek heeft een positief effect op de ontwikkeling van Alzheimer. Wanneer muziek persoonlijk en betekenisvol is voor het individu, beloven deze positieve effecten nog groter te worden.

## 1.2 Doel
Aan ons de opdracht om een applicatie te ontwikkelen waarbij we het leven van Alzheimer patiënten en de mensen eromheen verbeteren. Denk hierbij bijvoorbeeld aan verzorgers, familieleden of vrienden. Muziek, waar persoonlijke herinneringen aan zijn gekoppeld, wordt opgehaald om mooie momenten te creëren in het heden over het verleden. Zo gaan cognitieve functies minder snel achteruit en wordt de emotionele gemoedstoestand mogelijk verbeterd. Daarnaast kunnen we deze ervaring gebruiken om de relatie tussen patiënt en vriend/familie/verzorger te verbeteren.

## 1.3 Hoofdvraag
Onze hoofdvraag luidt: “Hoe versterk je de band tussen vrienden/familie/verzorgers en Alzheimer patiënten door middel van persoonlijke muziek, gekoppeld aan herinneringen, op te halen en vast te leggen?”

## 1.4 Deelvragen
Hoe vinden we persoonlijke muziek bij een Alzheimer patiënt die al in een zodanig vergevorderd stadium zit, dat hij/zij niet meer in staat is om dit zelf aan te geven?
Hoe vinden we persoonlijke muziek bij een Alzheimer patiënt waarbij vrienden/familie/verzorgers ook geen idee hebben van wat hij/zij mooie muziek vindt.
Hoe zorgen we ervoor dat het Spotify account van een verzorger kunnen gebruiken voor de app, zonder dat dit account er door wordt beïnvloed?
Account gebruiken van Alzheimer patiënt?
Dubbele inlog vermijden
Premium account noodzakelijk
Hoe kunnen we veilig en vertrouwelijk omgaan met de verzamelde data.
Hoe zit het met de privacy van de patiënt en hoe gaan wij daarmee om? (AVG)
Gaan we ons daar nu op focussen? Bedenken of dit nu noodzakelijk is!
Hoe kunnen we de Google Home / Amazon Alexa User Voice Interface integreren binnen onze app?
Hoe kunnen de algoritmes van Spotify gebruikt worden bij het zoeken van muziek?
2.5 Core functionality
De gebruiker moet via een muziek streaming platform nummers kunnen opzoeken en afspelen. Om deze vervolgens te kunnen liken of op te slaan als herinnering. Bij deze herinneringen kan tekst, audio en foto worden toegevoegd. Deze opgeslagen herinneringen en nummers kunnen terug worden gekeken/geluisterd.

## 1.6 Requirements
Functional:
- Account aanmaken.
- Inloggen (op Spotify / Apple Music / Deezer).
- Muziek kunnen zoeken.
- Muziek kunnen liken.
- Opslaan van muziek als herinneringen.
- Afbeeldingen koppelen aan herinneringen.
- Audio koppelen aan herinneringen.
- Video koppelen aan herinneringen.
- Aanpassen van herinneringen.
- Emoties toevoegen aan herinneringen.
- Playlist samenstellen.
- Muziek zoeken op thema/jaar.
- Suggesties op maat.
- Slide show op ander (tweede) scherm.
- Categorieën van herinneringen / emoties.
- Tijdlijn voor het weergeven van herinneringen
- Non-functional:
- Applicatie moet laagdrempelig zijn.
- Herinneringen moeten snel toegevoegd kunnen worden.

## 1.7 MoSCoW
MoSCow is een methode om de prioriteit per requirement in te schatten. We hebben dit weergegeven in deze tabel:

**Must have**
- Herinnering aanmaken
- Tekst toevoegen aan herinnering
- Herinnering terugkijken
- Inloggen Spotify
- Muziek zoeken
**Should have**
- Muziek toevoegen aan herinnering
- Audio toevoegen aan herinnering
- Afbeelding toevoegen aan herinnering
- Muziek opslaan in favorieten
**Could have**
- Account aanmaken
- Inloggen
- Aanpassen herinnering
- Playlist samenstellen
- Video toevoegen aan herinnering
- Categorieën toevoegen
- Slideshow herinneringen
**Would have**
- VUI
- Suggesties op maat
- Password hashing
- Voldoen aan AVG

## 1.8 Details
Om ons te verdiepen in de context van deze applicatie, hebben we gebruik gemaakt van de DETAILS methode:

- Device: Mobiel
- Environment: Voornamelijk binnen, buiten
- Time: Hele dag
- Activity: Zingen, luisteren, dansen
- Individual: Laagdrempelig, simpel, one-primary-action-per-screen
- Location: In een verzorgingstehuis / thuis / tuin
- Social: Vriend/familielid/verzorger en patiënt, inloggen en delen door deze personen.

## 1.9 User Scenario
- Wie is de gebruiker? Een Alzheimer patiënt, zijn verzorg(st)ers, familieleden en vrienden.
- Wat wil de gebruiker? Herinneringen opslaan en ophalen door middel van muziek.
- Waar gaat de gebruiker het gebruiken? Thuis of buiten (in de buurt van het huis).
- Waarom wil de gebruiker het gebruiken? De band tussen vrienden/familie/verzorger versterken door middel van het ophalen van herinneringen met muziek. Om de emotionele toestand positief te beïnvloeden. Om cognitieve vaardigheden minder hard af te laten glijden.
- Hoe gaat de gebruiker het gebruiken? De verzorger zal een nummer opzoeken via de telefoon voor de patiënt. De patiënt krijgt optioneel bijbehorende afbeeldingen/video/audio te zien/horen. Bij de juiste muziek kunnen gerelateerde herinneringen op worden gehaald en vast worden gelegd binnen de app. Herinneringen kunnen te allen tijde terug worden gekeken.

# 2. Planning
Om overzicht te houden over wat er allemaal moet gebeuren, hebben we besloten samen te gaan werken in Trello. Daarna hebben we toch maar besloten om dit om te zetten naar GitHub Projects. Dit omdat iedereen dan op een simpele manier alle issues kan koppelen aan taken. Zo blijft alles op één plek en zijn verbanden makkelijker te trekken. Alle issues krijgen een bepaalde tag (bijvoorbeeld development) en worden taken toegewezen aan één of meerdere personen. 

# 3. Schetsen
Vervolgens heeft iedereen in ons team schetsen gemaakt van belangrijke flows van het prototype. Deze hebben we tegen het licht gehouden, om zo ideeën samen te voegen en van de beste onderdelen een geheel te maken.

![image](https://user-images.githubusercontent.com/43337909/85992837-c0250880-b9f5-11ea-9453-5b6cf08935de.png)

# 4. Desk research
Marnix en Martijn hadden ons een aantal artikelen gestuurd met informatie over hoe muziek ons brein triggered, hoe Spotify daar met z'n algoritmes een rol in speelt en hoe dit allemaal technisch werkt. Zeer relevant voor onze case. Omwille van tijd, hebben we besloten om de artikelen om te splitsen en samen te vatten. Zodat iedereen de samenvattingen kan lezen van alle artikelen. Ik heb een artikel gekozen met betrekking tot het Spotify algoritme. Hoe kent Spotify jou zo goed als gebruiker en is het in staat om muziek voor te schotelen die perfect aansluit bij jouw smaak?

## 1. How Does Spotify Know You So Well?
Ciocca, S. (2017, 10 Oktober). How Does Spotify Know You So Well? Geraadpleegd van:
https://medium.com/s/story/spotifys-discover-weekly-how-machine-learning-finds-your-new-music-19a41ab76efe
<details>
  <summary><b>Samenvatting </b></summary>
<br>
Elke week krijgen zo'n 100 miljoen Spotify gebruikers een op maat gemaakte playlist. 30 nummers die perfect bij hun passen, zonder dat ze er ooit naar hebben geluisterd. Hoe werkt dit?

Het geheim van Spotify zit 'm in een mix van verschillende strategieën, gebruikt door andere muziek services, om een eigen krachtige 'discovery engine' te maken:

- **Collaborative Filtering** modellen. Deze worden ook gebruikt door Last.fm. Hierbij wordt jouw en andermans gedrag geanalyseerd.
- **Natural Language Processing (NLP)** modellen. Waarbij tekst wordt geanalyseerd.
- **Audio** modellen, waarbij rauwe audio tracks worden geanalyseerd.

### 1. Collaborative Filtering
Oorspronkelijk komt dit van Netflix, waarbij de rating van gebruikers wordt gebruikt om aanbevelingen te genereren voor anderen. Bij Spotify werkt dit met **impliciete feedback**. Zoals of een gebruiker een nummer opslaat, de pagina van de artiest daarna bezoekt, het nummer vaak luistert, etc. In het kort werkt dit zo:

```
“Hmmm… You both like three of the same tracks — Q, R, and S — so you are probably similar users. Therefore, you’re each likely to enjoy other tracks that the other person has listened to, that you haven’t heard yet.”
```

Spotify doet dit op grote schaal door met een complexe wiskundige formule van elke gebruiker en elk nummer een vector te creëeren (Een grootheid die zowel een grootte als een richting heeft; afkomstig uit de wiskunde). Zo worden alle vectors vergeleken en de meest vergelijkbare gematcht. 

### 2. Natural Language Processing (NLP)
Dit slaat op track metadata, nieuwsartikelen, blogs, en andere tekstvormen. Deze techniek is een verhaal opzich, maar in de kern crawlt Spotify het hele web en probeert te ontdekken op welke manier over muziek wordt gesproken (sentiment), welke muziek en artiesten ermee worden vergeleken, etc. Zo wordt er een lijst gemaakt met veelgebruikte woorden van een nummer of artiest en wordt per woord een score gegeven.

### 3. Raw Audio Models
Bij nieuwere nummers die niet in de andere twee modellen worden meegenomen, gebeurt dat hierbij wel. Dit is mogelijk door **convolutional neural networks**. Een techniek die ook bij gezichtsherkenning wordt gebruikt. 

Dit ziet er zo uit:
![image](https://user-images.githubusercontent.com/43337909/82805677-ae939280-9e84-11ea-9129-f9ad9e43ac36.png)

De audio frames (spectogram links) gaan door de convolutional layers (de dikke staven). Om vervolgens door de 'global temporal pooling' laag te gaan, waarbij over de hele tijd as wordt gegaan en statistieken worden berekend over de geleerde features van de tijd van het nummer (ziek ingewikkeld). Na de berekening door het neural network, komt de time signature, key, mode, tempo, en loudness eruit. Hiermee kunnen nummers vergeleken worden. 
</details>

# 5. Gesprek opdrachtgever
Op 22 mei hebben we onze eerste versie van het prototype gepresenteerd aan de opdrachtgever. We kregen veel goede feedback:

- Het is een goed idee om accounts op te splitsen.
- Misschien kan je t.o.v van de gebruiker (verzorger) andere content weergeven. Dus niet dat alle content samenkomt.
- Misschien kunnen jullie wat meer communiceren dat de app een herinnering apps is, i.p.v een muziek app. Ons idee hierbij is om een kleine uitleg toe te voegen voordat de gebruiker de app gaat gebruiken. Voor de zero state kan je een mini uitleg animeren over de app.
- Kijk of er apps bestaan die herinneringen oproepen zonder muziek. Hoe wordt dit gebruikt? Misschien leuk om even naar de kijken!
- De tone of voice (de manier waarop de applicatie tegen je praat) is best persoonlijk. Hier kunnen we ons ook nog meer in verdiepen.
- Er zijn twee verschillende lagen in het interface. Het interface waarbij de muziek wordt weergegeven lijkt een beetje op spotify. Kan dit niet beter in een “conversational UI”? Dit is misschien meer consistent.
- Als je nog geen favorieten hebt, kan je algemene suggesties weergegeven (op basis van geslacht / leeftijd of misschien kan je nog een extra keuze geven over genre) . Dit zijn dus “start suggesties”. Als er al favorieten zijn kan je misschien een “suggestie-scherm” toevoegen.
- Stel een patiënt begint emoties te tonen of te praten, hoe laat je dit zien bij de herinneringen? Rebecca zegt: “misschien kan je een herinnering wat opener maken als je patiënt wel reageert maar niet heel duidelijk.” Wat gebeurt er met het sociale contact? Positieve of negatieve emotie? Hoe geef je dit weer? Je zou herinneringen bijvoorbeeld kunnen opsplitsen in positieve / negatieve herinneringen, verhalen, emoties.
- Misschien kunnen de verzorgers wel een individuele reactie toevoegen. Sommige patiënten hebben ook “hun type reactie”. Ons idee hierbij is om een structuur toe te voegen die van simpel naar complex gaat (boomstructuur). De user kan er zo diep in gaan als hij wilt.
- Misschien kan je bij de herinnering een kort en krachtige feature toevoegen. Denk aan een steekwoord of emoji in 1 a 2 taps?
- Als een herinnering niet meer wordt gekozen langzaam wegfaden. Ook kan je de reacties op de herinnering verzamelen en analyseren. “Welke komen vaker voor en welke niet?” Er moet dan wel telkens een data analyse gemaakt worden.
- Hoe helpt muziek bij dagelijkse functies die voor verzorgers moeizaam zijn? Je zou een categorie muziek kunnen toevoegen die deze functies verbeterd. Misschien later als extensie.
- Als je vroeg genoeg begint (iemand met alzheimer fase 1), kan de applicatie zo waardevol mogelijk zijn. Je kan genoeg data verzamelen. Als een patiënt in een latere fase zit kan dit invloed hebben op de (vorm van) interactie.

In het kort Voor de volgende keer:

- Meer consistentie in conversational flow (zo persoonlijk mogelijk, minder “screen design”)
- Zorg voor een persoonlijke tone of voice.
- Personaliseer muzieknummers. Denk aan suggesties.
- Hoe laat je het resultaat van de herinnering zien? Gebruik bijvoorbeeld steekwoorden, emoties of voeg zelf tekst toe.
- Wat doet de muziek met dagelijkse functies? (Dit kan later toegevoegd worden)
 