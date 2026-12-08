# Smaakbronnen: hoe je ze leest

Getest in december 2026. Lukt iets niet meer, zeg dat de gebruiker en val terug op zelf invullen.

## Spotify (Spotify-koppeling in Claude)

De gebruiker zet zelf de Spotify-koppeling aan in Claude (Settings > Connectors > Spotify). Daarna gebruik je de zoektool van Spotify. Die werkt met gewone zinnen.

Wat goed werkt:
- **Gevolgde artiesten**: zoek met "artiesten die ik volg" (geeft er tot 20 per keer; vraag zo nodig nog eens met "meer artiesten die ik volg").
- **Aanbevelingen op basis van smaak**: "artiesten die passen bij mijn smaak", "nieuwe artiesten die lijken op wat ik luister".
- **Recent geluisterd**: "wat heb ik de laatste tijd geluisterd".
- **Opgeslagen nummers en albums**: "mijn opgeslagen albums".

Wat niet goed werkt:
- "Mijn meest beluisterde artiesten" geeft vaak alleen de jaarlijsten van Spotify ("Jouw favoriete nummers van 2026") terug, zonder de artiesten erin. Gebruik dan gevolgde artiesten, recent geluisterd en aanbevelingen samen, en vraag de gebruiker welke artiesten echt favoriet zijn.
- Concerten en tourdata geeft de Spotify-koppeling niet. Die zoek je op het web.

Gebruik de Spotify-koppeling alleen om te lezen. Sla niets op en maak geen playlists, tenzij de gebruiker erom vraagt.

## Letterboxd (films)

Probeer het in deze volgorde:

1. **Eerst via Claude in Chrome.** Leg uit hoe je die aanzet (zie Goodreads hieronder). Open `https://letterboxd.com/<gebruikersnaam>/films/by/entry-rating/` en lees per film de titel, het jaar en de sterren van de gebruiker. Blader verder met `page/2/` enzovoort, tot hooguit 300 films. Kijk ook op `https://letterboxd.com/<gebruikersnaam>/likes/films/`. Zo zie je alle films, niet alleen de laatste. De ingebouwde browser van de Claude-app werkt op dezelfde manier.
2. **Zonder Chrome: de RSS-feed.** `https://letterboxd.com/<gebruikersnaam>/rss/` lukt zonder browser en zonder inloggen. Daarin staan de laatste 50 activiteiten: titel, jaar, sterren (soms leeg), datum gekeken, herkijk en like. Gebruik dit ook bij elke ronde om nieuwe films op te pikken.
3. **Anders de export laten delen.** Letterboxd > Settings > Import & Export > Export your data geeft een zip met `ratings.csv`. Laat de gebruiker die in de chat zetten.
4. **Anders zelf een lijstje** met films die de gebruiker goed vond.

Kijk naar films met 4 sterren of meer en likes: regisseurs, landen, genres, documentaire of niet. Daar zoek je bij: filmhuizen, festivals (IFFR, IDFA, Imagine, Film by the Sea), voorpremières, Q&A's, filmconcerten.

## Goodreads (boeken)

Probeer het in deze volgorde. Het gewoon ophalen van de pagina lukt niet, want Goodreads blokkeert dat. In een echte browser lukt het wel.

1. **Eerst via Claude in Chrome.** Leg de gebruiker uit: "Claude in Chrome is een extensie waarmee Claude in je eigen Chrome mag meekijken. Installeer hem via claude.ai/chrome en zet hem aan in Claude. Is je Goodreads-profiel openbaar, dan hoef je niet in te loggen." Vraag de link naar het Goodreads-profiel (het getal in `goodreads.com/user/show/<id>`). Open dan `https://www.goodreads.com/review/list/<id>?shelf=read&sort=rating&per_page=100` en lees per boek de titel, de schrijver en de sterren van de gebruiker. Blader verder met `&page=2` enzovoort, tot hooguit 300 boeken. Is het profiel privé, vraag de gebruiker dan in te loggen in Chrome of het profiel openbaar te zetten. De ingebouwde browser van de Claude-app werkt op dezelfde manier.
2. **Anders de export laten delen.** Goodreads > My Books > Import and export > Export Library. De gebruiker krijgt een bestand (csv, soms als zip) met elk boek, de schrijver, de eigen sterren (My Rating) en de plank. Laat de gebruiker dat bestand in de chat zetten. Is het een zip, pak hem uit en lees de csv.
3. **Anders zelf een lijstje.** Vraag de gebruiker vijf tot tien boeken of schrijvers die hij of zij goed vond, en eventueel een paar die tegenvielen.

Daar zoek je bij: boekpresentaties, schrijversavonden, literaire festivals, lezingen in boekhandels en bibliotheken, theaterbewerkingen van boeken.

## SoundCloud

Gewoon ophalen lukt niet (de pagina laadt alleen in een browser). Probeer het in deze volgorde:

1. **Eerst via Claude in Chrome.** Vraag de SoundCloud-naam (het stuk na `soundcloud.com/`). Open `https://soundcloud.com/<naam>/following` (wie de gebruiker volgt) en `https://soundcloud.com/<naam>/likes` (gelikete tracks, met de artiest erbij). Scroll een paar keer zodat er meer laadt. Zet de artiesten, dj's en labels in `muziek.csv` met bron "SoundCloud". Is het profiel privé of leeg: vraag de gebruiker in te loggen in Chrome. De ingebouwde browser van de Claude-app werkt op dezelfde manier.
2. **Anders zelf noemen.** Vraag welke dj's, labels of feestjes de gebruiker volgt.

Daar zoek je bij: clubnachten, dj-sets, label-avonden, kleine festivals.

## Last.fm (voor wie scrobbelt)

Kan wel, maar alleen als de gebruiker Last.fm gebruikt. Vraag de gebruikersnaam en probeer `https://www.last.fm/user/<naam>`. Lukt het ophalen niet, vraag de gebruiker de top-artiesten van het afgelopen jaar te plakken.

## Agenda

Gebruik de agendakoppeling die de gebruiker in Claude heeft (bijvoorbeeld Google Calendar). Lees alleen of een moment vrij is. Noem geen details van afspraken in je tips.
