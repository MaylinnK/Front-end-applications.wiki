Vanwege de moeizame start met React had ik niet veel tijd om alles uit te zoeken en uit te werken, dus er waren nog een aantal dingen die ik had willen doen als ik meer tijd had.

* Code opsplitsen in meer componenten. In de radar chart code staat nu ook nog de code voor de tekst data. Dit zou netter staan in een apart component, maar i.v.m. te weinig tijd om dit te splitsen, heb ik het in de chart code laten staan.

~~~js
function textData(berry) {
      berry = d3.select('input[type="radio"]:checked').property("id");
      d3.select("h1").html(data[berry].name)
      d3.select("#firmness").html(data[berry].firmness.name)
      d3.select("#growth").html(data[berry].growth_time)
      d3.select("#harvest").html(data[berry].max_harvest)
      d3.select("#size").html(data[berry].size)
      d3.select("#smoothness").html(data[berry].smoothness)
      d3.select("#dryness").html(data[berry].soil_dryness)
    }
~~~

* Werken met ThreeJS. Ik wist al dat ik hier niet aan toe zou komen met deze opdracht, aangezien ik al veel vastliep met React. Toch wil ik nog wel onderzoeken hoe ThreeJS werkt, misschien voor een SRP.


### Nog te doen aan de visualisatie:  
- Animaties voor de grafiek. Hierbij wilde ik dat de lijnen meebewegen op het moment dat je op een andere berry klikt.
- Animaties voor de tekst. Hierbij wilde ik dat de letters 1 voor 1 ingetypt worden als je op een nieuwe berry klikt, zodat het wat meer dat matrix gevoel geeft.
- Animaties voor het inladen. Hierbij wilde ik een korte loading screen maken die bijvoorbeeld zegt "Getting berry data", met een ronddraaiende berry of een progressbar. Vervolgens zouden de radiobuttons 1 voor 1 in beeld komen met een animatie van width: 0px naar width: 180px. (niet te langzaam, anders wordt het storend)
- Ook wilde ik de overige data nog anders weergeven als er tijd over was. Data zoals 'soil dryness: 15' zegt niet veel, dus hier wilde ik tooltips bijzetten die uitleggen waar dat getal voor staat of gewoon een functie die de 15 omzet naar meer begrijpbare data zonder de tooltip.
- De radiobuttons laten nu niet netjes zien welke button er geselecteerd is, dit komt door een [svg probleem](https://github.com/MaylinnK/Frontend-Data/wiki/Problemen). Ik wilde dit oplossen door misschien een tweede svg te maken en deze via Javascript inladen op het moment dat iemand op een knop klikt.
