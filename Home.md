<img width="1433" alt="Screenshot 2022-09-16 at 09 55 01" src="https://user-images.githubusercontent.com/60781257/190587541-21f9f0eb-9199-4479-870b-e2c02195fdbf.png">

# _CSS BASICS:_

_CSS Celectors:_
***

_**.card**_
De card is het div element waar alle inhoud van het visitekaartje in zit. Ik heb ook een .card:hover element wat er voor zorgt dat de kaart groeit en een border krijgt. 

_**card__bio**_
Het element .card:hover .card__bio zorgt er voor dat de opacity van de tekst van 0 naar 1 wordt gezet.

_CSS Properties:_
***

_**Opacity**_
In mijn .card__bio heb ik de property opacity staan. Dit ziet er zo uit;
opacity: 0;

In mijn .card:hover .card_bio staat dan;
opacity: 1;

Opacity is de doorzichtbaarheid van een element. Als er opacity: 0; staat kan je er 100% doorheen kijken. Als er opacity: 1; staat kan je er niet door heen kijken.

**_Object-fit_**
Deze property heb ik staan in de achtergrond afbeelding. In de class card_image img heb ik staan;
object-fit: cover;

Dit betekent dat je de afbeelding als het waren in de eerder aangegeven maten van je kaartje zet.
Er zijn meerdere soorten waarden die je mee kan geven aan de property object fit.

* Fill       : De browser vult het gebied van de afbeelding en negeert de maten waardoor de afbeelding heel lang kan worden.
* Contain    : De browser laat de complete afbeelding zien.
* Cover      : De browser zorgt er voor dat je afbeelding past binnen de maten die je hebt aangegeven.
* None       : De browser negeert de opmaak van de property.
* Scale-down : De browser laat het hele plaatje zien. Dit lijkt op de waarde contain.

_Afbeelding schets:_

Hier onder staat een foto van mijn tweede tekening van mijn visitekaartje. 

<img width="411" alt="Screenshot 2022-09-06 at 12 11 20" src="https://user-images.githubusercontent.com/60781257/188609252-44a4f49c-8d06-4eba-888f-65321e329f90.png">

_Bronnen_
* Uitleg object-fit: https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit?retiredLocale=nl
* Ontwerp van de visitekaart is van: @lamchang op codepen
* Ontwerp van de star wars tekst is van: @scottbram op codepen

# _Visuele hierarchie:_

_Acht schetsen:_
***

1. Bij nummer een heb ik mijn naam in een speels lettertype gezet zodat het opvalt. Het is ook een groot font waardoor je er sneller naar kijkt. Doormiddel van een vakje onder mijn naam wordt je naar mijn biografie geleid. Achteraf kwam ik er achter dat het op een grafsteen lijkt.

2. Ik heb hier mijn naam verticaal geschreven. Dit valt extra erg op omdat het ook nog eens heel groot is. Direct daar naast staat de tekst in een eigen vakje.

3. Mijn naam heb ik hier schuin gezet met een peiltje als knop. Mijn job title is ook schuin maar mijn biografie is dan weer recht. Ook weer in een eigen vakje.

4. Bij nummer vier heb ik alleen de T heel groot getekend. Er staat: ic T homas. Ict en Thomas dus. Onder de T staat in een eigen vakje mijn job title en daaronder weer mijn biografie.

5. Hier wilde ik het minimaal houden. Het idee was dat alleen mijn naam zichtbaar was en als je er overheen ging met je muis zou de rest uitschuiven. Op deze manier gebruik je veel wit waardoor je maar een dink kan lezen.

6. Hier heb ik het zelfde idee als met nummer 5 maar dan met alleen een grote letter T. Dit kan je niet missen.

7. Ik heb hier mijn naam verticaal staan maar met de letters rechtop. Het lijkt alleen een beetje op de achterkant van een speelkaart. Aan de zijkanten staat de minder relevante informatie.

8. Mijn naam staat hier boven aan in het groot met mijn job title er weer onder. Daaronder is een knop met een explosie daaronder zodat je aandacht daarnaartoe getrokken wordt.

![IMG_5198](https://user-images.githubusercontent.com/60781257/188859910-580e8f4c-02be-47c7-92ba-e3238a759fd1.jpeg)
![IMG_5199](https://user-images.githubusercontent.com/60781257/188859942-477c195f-c3b4-4dfe-bfa0-c9dcbe3f91c6.jpeg)

_Definitieve schets:_
***

Ik wilde voor een minimalistische webpagina maken met mijn naam diagonaal geschreven. Mijn naam is heel groot zodat je het niet kan missen. De kleur van de tekst is wit op zwart zodat het meer naar voren komt. Ik heb een paarse vorm onder een deel van mijn tekst om het wat interessanter te maken.

![IMG_5201](https://user-images.githubusercontent.com/60781257/188861676-b67b95ca-150a-4ecc-93e9-edcac3c5384c.jpeg)