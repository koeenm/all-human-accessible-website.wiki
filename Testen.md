# Testen

In deze kop is te zien hoe ik de website test door middel van bijvoorbeeld een Lighthouse test, of een handmatige test. Ook test ik de website op kleur en contrast.

## Lighthouse test 

Ik heb een Lighthouse test gedaan op de website en ben daarmee tot een paar conclusies gekomen.

![lighthouse test](https://i.imgur.com/O6RTDj3.png)

De website lijkt goed toegankelijk te zijn, alleen is het contrast van de achter- en voorgrond niet hoog genoeg. Dit is een aandachtspunt waar ik goed in kan verdiepen door middel met een CCA test. Daarmee kan ik precies de kleur en contrast meten, en daardoor een beter contrast maken, zodat de eindgebruiker beter de website kan gebruiken. 

Ik zoomde even verder in op waar het probleem precies zat, en zag dat dit de h1's waren bij de kleine plaatjes die ik onderaan de pagina heb geplaatst.

![contrast probleem](https://i.imgur.com/GnWItQ4.png)

Ik kan dit probleem oplossen door bijvoorbeeld een achtergrond met een hoog contrast achter de tekst te zetten, maar hierdoor ga je het plaatje wel een stuk minder goed kunnen zien. Of ik kan de tekst buiten het plaatje neerzetten, maar dat zou weer voor mogelijke verwarring kunnen zorgen. Dus hier moeten we met zijn allen in het groepje nog even goed naar kijken, en communiceren hoe we dit het beste kunnen gaan oplossen.

## Tab test

De website tabt op een chronologische manier, maar de tab focus ziet er nog niet mooi uit, en hij slaat een paar plaatjes over, die plaatjes zijn overigens niet per se nodig voor het gebruik van de website, maar het zou wel goed zijn als je ze nog even goed kan bekijken. Dit kan ik laten gebeuren door middel van de tabindex. Ook zou het mooi zijn om een mooiere focus state te hebben en misschien wel een kleine animatie erbij maken.

![huidige focus state](https://i.imgur.com/DAXZEKr.png)

Dit ziet er namelijk nog niet heel mooi uit, en wellicht ook niet heel duidelijk. We kunnen het wel zo maken zoals ik op een andere website die ik heb gemaakt heb gedaan, of iets in die richting: 
 
![tab focus gif](https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExNzFqbDZxZmJ3bTRuenFqeWZ4MzI4Njl5YXBkejhnNmY3a3dtZXJjNCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/BJOzfdn47W0lguBn0l/giphy.gif)

Dit is te maken door het element aan te duiden in de css en daarachter :focus te zetten. Dan kan je de eigenschappen van het element bewerken, wanneer het element gefocusd is.

