# Dag 1 (22 november)
Dag 1 begon meteen 'goed'. Omdat we weer met een nieuw vak begonnen, besloot ik te checken of we nog op dezelfde plek zaten. Ik moest hiervoor de nieuwe website gebruiken en hier stond geen locatie. Ik heb verder op Github, DLO en Teams gecheckt of er een locatie was aangegeven, maar ik kon het nergens vinden, dus dacht ik dat we online les hadden. Dit bleek uiteindelijk niet het geval, waardoor ik te laat op school aankwam en de eerste les over React miste.  
Ik had me ook niet ingesteld op naar school gaan, dus ik had geen focus. Daarom besloot ik naar huis te gaan en daar een paar tutorials te bekijken over React. Deze tutorials waren vaak echter 2-5 uur lang, dus er was niet veel keuze. Ik heb een paar kortere tutorials bekeken en geprobeerd mijn Front-end Data opdracht in React te zetten. Helaas snapte ik hier zo weinig van dat ik niet veel verder kwam dan een React app via Node draaien.

# Dag 2 (23 november)
Vandaag was ik van plan om een korte samenvatting te vragen van de eerste les aan de docent. Dit lukte echter niet snel, aangezien zo'n beetje de hele klas vragen had en elke vraag 15-30 minuten duurde om te beantwoorden. Ik heb daarom in de ochtend nog geprobeerd zelf aan de slag te gaan met React, maar ik kwam er nog steeds niet uit. Ik heb van zo'n 12 uur 's middags gekeken of de docent al vrij was, maar zoals ik al zei, elke vraag duurde lang en ik zag aan de andere kant van de gang ook veel studenten steeds omkijken of ze al hun vraag konden stellen.  
Rond 2 uur ben ik aan de andere kant van de gang gaan zitten om maar wat sneller aan de beurt te komen. Angelo heeft mij een korte uitleg gegeven over hoe React werkt en heeft geholpen met wat voorbeelden van wat het kan doen. Hiermee ben snap ik beter wat ik moet doen, ook hebben we even gepraat over ThreeJS. Dit lijkt me heel interessant om te leren, maar even teveel om nu tegelijk met React te doen. Misschien dat ik meer kan leren over ThreeJS voor een SRP.  
Naast ThreeJS heeft Angelo mij ook geholpen met SVG's inladen als background-images in CSS. Dit werkte namelijk niet, aangezien ik steeds een route error kreeg.  
Angelo zei dat het misschien een verandering is in de nieuwere versie van React en dit bleek inderdaad waar te zijn. Ik laad de SVG's nu in door de code in een [SVG URL Encoder](https://yoksel.github.io/url-encoder/) te gooien en de uitkomst in CSS te zetten.

# Dag 3 (24 november)
Vandaag hebben we een les gehad van twee oud-studenten over ThreeJS. Hierbij hebben we gezien wat we ermee kunnen maken en wat basiskennis over hoe het werkt. Ik wil dit nog steeds onderzoeken voor een SRP, maar het lijkt me heel ingewikkeld om het zelf aan te leren.  
Het plan was om vandaag om de knoppen in mijn visualisatie om te zetten naar React.

<img src="https://github.com/MaylinnK/Frontend-Data/raw/main/afbeeldingen/design3.PNG?raw=true" width="800px">

Ik heb hier de bestanden voor aangemaakt en een korte code geschreven om data te fetchen, maar dit werkt nog niet. Ik ben vroeg naar huis gegaan omdat de gang vandaag opmerkelijk druk was. Meerdere klassen die luid praatten, op onze tafel gingen zitten kletsen en de support groep naast ons die zeer luid duidelijk wilden maken dat ze het niet eens waren met de regering. Ik had hier vandaag geen geduld voor.

# Dag 4 (25 november)
Vandaag ben ik thuis gebleven om aan de opdracht te werken en documentatie te schrijven i.v.m. een rustigere werkomgeving. Ik heb na veel errors eindelijk de data op kunnen halen.

~~~jsx
import { createContext, useState, useEffect } from "react";

const StarWarsContext = createContext(null);

export const StarwarsProvider = ({ children }) => {
  const [json, setJson] = useState(null);
  useEffect(() => {
    fetch("https://pokeapi.co/api/v2/berry/").then((starwarsData) => starwarsData.json())
    .then(data => {
      setJson(data)
    })
  }, []);

  return (
    <StarWarsContext.Provider value={json}>{children}</StarWarsContext.Provider>
  );
};

export default StarWarsContext;
~~~

De namen moeten nog aangepast worden, ik heb de voorbeeld code exact overgenomen om uit de rabbit hole van errors te komen. Ik heb verder geprobeerd de berry namen in de browser weer te geven, maar hierbij heb ik nu twee problemen. Het eerste probleem is dat er maar één naam tevoorschijn komt. Ik denk te weten hoe dit komt, maar ik weet nog niet hoe ik dit op ga lossen. Het tweede probleem is dat de naam zonder errors wordt aangepast als ik het array getal update, maar als ik de pagina refresh, dan krijg ik plotseling een lijst aan undefined errors bij `data.length`.

~~~js
import { useContext } from "react";
import StarWarsContext from "../providers/StarwarsContext";

const Name = () => {
  let data = useContext(StarWarsContext);
  data = data?.results;
  console.log(data);
  for (let i = 0; i < data.length; i++) {
    return <h1>{data[1].name}</h1>;
  }
  //  return <h1>"hey"</h1>
};

export default Name;
~~~

Ik vermoed dat dit een async probleem is, maar ik weet niet hoe ik dit in React op moet lossen.

# Dag 5 (26 november)
Vandaag heb ik om hulp gevraagd met het refresh probleem, Vincent heeft dit opgelost door de loop in een if-statement te zetten. Zo wordt er eerst gechecked of er data is, zo niet, dan returned hij "hey" in plaats van een error. Dit heeft het probleem opgelost.  
Vervolgens moest ik het probleem van 1 weergegeven naam nog oplossen. Hierbij heeft Angelo geholpen door .map in de return te zetten, in plaats van er om heen.

~~~js
const Name = () => {
  let data = useContext(BerryContext);
  console.log(data);
  if (!data) {
    return <h1>"hey"</h1>;
  }
  return (
    <>
      {data.map((berry) => (
        <Fragment key={berry.id}>
          <input type="radio" name="berry" id={berry.id -1} value={berry.name}></input>
          <label htmlFor={berry.id -1}>
            {berry.name}
            <img src={`/${berry.name}.png`} />
          </label>
        </Fragment>
      ))}
    </>
  );
~~~

Hierna ben ik verder gaan werken aan de nav, dit ging goed tot ik de knoppen probeerde aan te klikken. Dit werkte niet omdat de ID's van de berries uit de dataset moeten komen, maar de data die ik nu heb opgehaald heeft dit niet. Ik moet nog door de linkjes loopen om alle data op te halen.  
Dit probeerde ik te doen door, net als bij de Front-end Data opdracht, in 2 functies de data op te halen, linkjes eruit te halen en hier dan de data uit te fetchen.  
Dit deed ik met een aantal globale variabelen, aangezien de laatste functie een exporteerbaar object moest zijn (dacht ik). Dit lukte echter niet, Angelo heeft hier ook bij geholpen en heeft mij uitgelegd dat je in React componenten geen globale objecten kunt gebruiken. Hij heeft de drie functies samengevoegd en alles in de useEffect() gezet. De data wordt nu goed opgehaald en doorgegeven, dus de knoppen werken ook weer.  
Verder heb ik nog de SVG's van de knoppen en de nav toegevoegd.

<img src="https://github.com/MaylinnK/Front-end-applications/blob/main/public/designappli1.PNG?raw=true" width="700px">