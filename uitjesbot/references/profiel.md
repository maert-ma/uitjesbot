# Het uitjesprofiel

Het profiel is het geheugen van de uitjesbot. Hoe rijker het is, hoe beter de tips. Gooi dus geen gegevens weg: bewaar alles wat je uit de bronnen haalt, en maak daar een smaakkaart van die je bij elke ronde gebruikt.

## De map

Werk met een map `uitjesbot/` (in een gekoppelde map, zie SKILL.md) met deze bestanden:

| Bestand | Wat erin staat |
|---|---|
| `profiel.md` | De smaakkaart en de praktische gegevens (vorm hieronder). Dit lees je bij elke ronde helemaal. |
| `films.csv` | Alle films uit Letterboxd of zelf genoemd: titel, jaar, regisseur, land, sterren, like, datum gekeken, herkijk. |
| `boeken.csv` | Alle boeken uit Goodreads of zelf genoemd: titel, schrijver, jaar, sterren, plank, datum gelezen. |
| `muziek.csv` | Alle artiesten uit Spotify of zelf genoemd: artiest, genre, bron (gevolgd, recent, aanbevolen, zelf), eerste keer gezien, laatst gezien, tourpagina. |
| `logboek.csv` | Elke tip die je stuurde: datum, titel, soort, plaats, datum uitje, met wie (alleen, samen, kinderen), waarom, oordeel (leuk, niet, gekocht, geen reactie), reden. |
| `meldingen.csv` | Kaartverkoop-meldingen: artiest, concert, plaats, verkoop vanaf, gemeld op. |
| `bronnen-lokaal.csv` | Plekken in de buurt waar je elke ronde kijkt: naam, soort (uitagenda, podium, filmhuis, theater, boekhandel, museum, kinderen), plaats, link naar de agenda, past bij, laatst gecontroleerd. |

Vul de csv-bestanden aan, overschrijf ze niet. Wat nieuw is krijgt een nieuwe regel; wat veranderd is (andere sterren) pas je aan.

Kan je geen map gebruiken? Bewaar dan alleen `profiel.md` (in het geheugen of in de geplande taak), maar maak de smaakkaart dan extra concreet: met namen, titels en sterren erin.

## Vorm van profiel.md

```
# Uitjesprofiel van <voornaam>
Laatst bijgewerkt: <datum>. Bronnen: <Spotify-koppeling, Letterboxd <naam> (via Chrome, 412 films), Goodreads (via Chrome, 230 boeken), zelf verteld>.
Bronnen helemaal ververst: <datum>. Laatste kleine verversing: <datum>.

## Smaakkaart

### Muziek
- Kern: <de 5 tot 10 artiesten die er echt toe doen, met waarom: "Froukje (gevolgd, veel recent geluisterd)">
- Genres en scenes: <bijvoorbeeld "Nederlandstalige indiepop", "melodische house">
- Live-voorkeur: <kleine zalen of festivals, staan of zitten, dansen of luisteren>
- Nieuw ontdekt de laatste tijd: <artiesten die recent opdoken>

### Films
- Favoriete makers: <regisseurs met 2 of meer films van 4 sterren of meer, met de titels>
- Wat steeds terugkomt: <landen, genres, thema's, periodes, documentaires>
- Wat tegenvalt: <wat 2 sterren of minder kreeg, als patroon: "grote superheldenfilms">

### Boeken
- Favoriete schrijvers: <met de titels en sterren>
- Genres en thema's: <literaire thrillers, non-fictie over ...>
- Wat tegenvalt: <patroon>

### Verder
- <sport, natuur, eten, musea, theater, cabaret, workshops, markten: wat de gebruiker vertelde>

### Haakjes om op te zoeken
Concrete dingen om elke ronde naar te zoeken. Dit is het belangrijkste deel van de kaart.
- Makers: <regisseurs, schrijvers, artiesten, cabaretiers> -> nieuwe film, boekpresentatie, tour, voorstelling
- Bewerkingen: <favoriete boeken of films> -> toneelversie, verfilming, filmconcert, tentoonstelling
- Festivals die passen: <bijvoorbeeld IFFR, Le Guess Who, Crossing Border>
- Plekken die passen: <podia, filmhuizen, boekhandels, musea in de buurt die bij de smaak horen>

## Uitjes met kinderen (alleen als de gebruiker kinderen noemde; anders weglaten)
Welke kinderen: <eigen kinderen, neefjes, kleinkinderen>. Op welke momenten: <zondagmiddag, schoolvakanties>
Kinderen: <voornaam of "kind 1">, <leeftijd>: <waar ze gek op zijn, bijvoorbeeld dinosaurussen, klimmen, Minecraft, dieren, voetbal>
Wat werkt: <buiten, bewegen, iets maken, voorstelling van hooguit een uur>
Wat niet werkt: <lang stilzitten, te druk, lange autoritten>
Haakjes voor de kinderen: <kindervoorstellingen, kinderfilms in het filmhuis, workshops, musea met kinderprogramma, dierenparken, speelbossen, evenementen in de schoolvakantie>

## Praktisch
Woonplaats: <plaats> (<lat>, <lon> voor het weer)
Schoolvakantieregio: <noord / midden / zuid> (alleen bij kinderen)
Reizen: <auto / ov / fiets>. Maximaal: <30 minuten; voor iets bijzonders 1 uur; met kinderen <...>>
Met wie: <alleen / partner / vrienden / kinderen>, per moment: <...>
Budget: <bijvoorbeeld tot 40 euro p.p., voor iets bijzonders meer>
Liever niet: <te laat, te druk, staan, ...>

## Ritme
Momenten: <zaterdag hele dag, zondagmiddag met de kinderen, maandagavond>
Tips sturen op: <donderdag 19:00>
Agenda gebruiken: <ja, via Google Calendar / nee>
Kaartverkoop-alerts: <ja/nee>, gebied: <heel Nederland / binnen de reisafstand>

## Wat de duimpjes leren
Patronen uit het logboek, in gewone zinnen, met het aantal keer:
- <"Filmhuis met Q&A: 4 keer leuk">
- <"Alles in Amsterdam op zaterdagavond: 3 keer te ver of te druk">
- <"Met de kinderen: buiten en bewegen 5 keer leuk, musea 2 keer niet">
```
