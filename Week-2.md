# Dag 6 (29 november)
Vandaag ben ik begonnen aan de D3 grafiek in React te zetten. Ik dacht dat dit een simpele opdracht zou zijn, maar dit bleek veel ingewikkelder dan verwacht. Het voorbeeld was van een simpele bar chart, terwijl de code van mijn grafiek één grote clusterfudge is.  
Ik heb gegoogled naar voorbeelden en deze hebben het allemaal over het opsplitsen van de code. Dit heb ik echter al eerder geprobeerd en het enige dat ik hiermee bereikte was dat alles stuk ging.  
Ik werk vandaag vanuit huis, omdat ik verwachte dit snel op te lossen, dus ik zal morgen navragen of het misschien handiger is als ik een barchart in React verwerk in plaats van de radarchart.

Verder heb ik de documentatie wat verder uitgewerkt.

# Dag 7 (30 november)
Ik was van plan om vandaag wat vragen te stellen, maar ik kwam er op school achter dat er vandaag geen docenten zijn. Ik ben daarom zelf verdergegaan met klooien aan de code. Ik heb de code opgesplitst en in objecten verdeeld die ik inlaadt via React, maar hierbij kreeg ik steeds een callback error.  
~~~js
svg.select(".lines").call(lines);
svg.select(".axisses").call(axisses);
svg.select(".labels").call(labels);
svg.select(".area").call(area);
svg.select(".circles").call(circles);
~~~  
Met deze code laadde ik de objecten in, maar door de error werkte dit niet. Daarom heb ik besloten om dit te commenten voor nu. Vreemd genoeg werkt de grafiek nu als ik deze code commented laat. Ik heb echter wel een probleem met de data die overlapt als ik verschillende berries aanklik.  

# Dag 8 (1 december)
Ik heb vandaag om hulp gevraagd aan Angelo over de grafiek en hij heeft mij nog eens goed uitgelegd hoe D3 werkt in React. We hebben mijn code eerst schoongemaakt en vervolgens het probleem met de overlappende data opgelost. Toen ik begon met React leerde ik over hoe React werkt met className in plaats van class, dus had ik in mijn D3 code alle 'class' omgezet naar 'classname', waardoor de regel `svg.selectAll(".poly").remove();` niet meer werkte. De data had namelijk geen class, dus kon hij dit ook niet vinden.  
Na dit te hebben opgelost heb ik de peer review gedaan met Txai en Jordy, hiervan heb ik gedeeltelijk de feedback verwerkt. Ik ben morgen van plan de documentatie af te maken.  
Ik heb de tekst data ingeladen en de CSS gefixed. De tekst data code was nogal lang, dus dit heb ik aangepast met D3 om het in te korten.  

**Voor:**
~~~js
function textData(berry) {
    berry = document.querySelector('input[type="radio"]:checked').id;
    document.querySelector("h1").innerHTML = d[berry].name;
    document.getElementById("firmness").innerHTML = d[berry].firmness.name;
    document.getElementById("growth").innerHTML = d[berry].growth_time;
    document.getElementById("harvest").innerHTML = d[berry].max_harvest;
    document.getElementById("size").innerHTML = d[berry].size;
    document.getElementById("smoothness").innerHTML = d[berry].smoothness;
    document.getElementById("dryness").innerHTML = d[berry].soil_dryness;
   }
~~~

**Na:**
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
Ik had deze code ook nog in components op willen splitsen, maar ik had geen tijd meer om uit te zoeken hoe ik dit ging doen.

# Dag 9 (2 december)
Documentatie afgemaakt