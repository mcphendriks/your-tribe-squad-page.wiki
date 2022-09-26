* Analyseren
Voordat we gingen ontwerpen had ons team unaniem besloten om in een ruimte-achtig thema onze overzichtspagina. Om dit concept visueel te maken, stelde we een moodboard op binnen onze Miro pagina. Daarin kregen we allemaal een goed beeld van welke stijl we wilden uitstralen naar de gebruiker toe.


<img width="561" alt="Screenshot 2022-09-23 at 13 11 34" src="https://user-images.githubusercontent.com/106346778/191948472-b0bd922d-4b9e-4e13-be35-cec5c6684fb0.png">
<br>
<br>


**Onderstaand heb ik schetsen geschets ter inspiratie voor de squatpage C**
gezamenlijk als team is er een selectie van de beste ideeën samengevoegd [Selectie schetsen](https://github.com/Stefan-Espant/your-tribe-squad-page/wiki/Index#ontwerpen)
<br>
<img width="500" alt="Screenshot 2022-09-21 at 12 06 56" src="https://user-images.githubusercontent.com/106346778/191774023-6c8819d7-8155-405b-8771-792f289d0568.jpg">
<br>
* Schets 1: In de 1e schets staat een maan in het midden met daarover heen alleerlei planten die om de maan rond draaien. Boven de maand staat de naam van de "squatpage" weergegeven.
* Schets 2: In de 2e schets staan allemaal doorlopende kaartjes met de mugshots weergegeven erin.
* Schets 3: In de 3e schets staat 1 cirkels onder elkaar weergegevens, in elke cirkel staan de mugshots per team vermeld.
* Schets 4: In de 4e schets staat het alfabet van A tot G vermeld. Als je dit alfabet afgaat met de muis weergeeft de mugshots zich doormiddel van een pop-up.

<img width="500" alt="Screenshot 2022-09-21 at 12 06 56" src="https://user-images.githubusercontent.com/106346778/191774028-df669340-802e-4068-8bfd-b4109a8f268b.jpg">
<br>

* Schets 5: In de 5e schets heb ik een bubble game getekend. Als je op de bubble klikt komt de mugshot te voorschijn.
* Schets 6: In de 6e schets staat een wereldkaart vermeld. Iedere squat heeft zijn eigen land op de kaart, doormiddel van een click op het desbetreffende land, komen de mugshots naar de voorgrond


# Responsive design 
<br>
Responsive design, wordt gebruikt om een ideale gebruikservaring te creëren op verschillende schermgroottes. 
Onderstaand wordt een breakdownschets weergegeven voor een mobiel scherm (S) t/m laptop scherm (xL). Daarnaast wordt de media-query code uitgelegd, hiervoor heb ik standaard maten gebruiken. De media-query voor de squatpage is als volgt -> (zie root in style.css) [Media query Squatpage](https://github.com/Stefan-Espant/your-tribe-squad-page/blob/main/styles/style.css)
<br>

_De breakdown schets weergeeft de CSS code weer:_
- De keyframe: De regel @keyframes specificeert de animatiecode. De animatie wordt gemaakt door geleidelijk van de ene set CSS-stijlen naar de andere te gaan.
- Position: De .Position. zorgt ervoor dat de maand/zon positie specifiek wordt gebruikt bij een element
- Display: Zorgt voor de controle van de layout.

**Breakdown Point**
Bij het 1e breakdown point (768 x 1024) krijgt mijn schermbreedte een andere layout te zien. 

_**De media query is als volgt opgebouwd:**_

```
Iphone X
/* Portrait and Landscape */
@media only screen 
  and (min-device-width: 375px) 
  and (max-device-width: 812px) 
```

```
Tablet: 
/* Portrait and Landscape */
@media only screen 
  and (min-device-width: 768px) 
  and (max-device-width: 1024px) 
```

```
Laptop: 
/* Portrait and Landscape */
@media only screen 
  and (min-device-width: 1366px) 
  and (max-device-width: 768px) 
```

```
High-res: 
/* Portrait and Landscape */
@media only screen 
  and (min-device-width: 1920px) 
  and (max-device-width: 1080px) 
```
}

<img width="500" alt="Screenshot 2022-09-21 at 12 06 56" src="https://user-images.githubusercontent.com/106346778/191957238-2c16d096-91f8-4a04-8ac9-8f1b3233891a.jpg">

