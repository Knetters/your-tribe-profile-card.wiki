# ## _CSS BASICS:_

----------------
_CSS Celectors:_
----------------
_**.card**_
De card is het div element waar alle inhoud van het visitekaartje in zit. Ik heb ook een .card:hover element wat er voor zorgt dat de kaart groeit en een border krijgt. 

_**card__bio**_
Het element .card:hover .card__bio zorgt er voor dat de opacity van de tekst van 0 naar 1 wordt gezet.

----------------
_CSS Properties:_
----------------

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

----------------
_Afbeelding schets:_
----------------

Hier onder staat een foto van mijn tweede tekening van mijn visitekaartje. 

<img width="411" alt="Screenshot 2022-09-06 at 12 11 20" src="https://user-images.githubusercontent.com/60781257/188609252-44a4f49c-8d06-4eba-888f-65321e329f90.png">

_Bronnen_
* Uitleg object-fit: https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit?retiredLocale=nl
* Ontwerp van de visitekaart is van: @lamchang op codepen
* Ontwerp van de star wars tekst is van: @scottbram op codepen
***

