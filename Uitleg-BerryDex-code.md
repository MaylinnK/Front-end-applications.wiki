## App.js
In de App.js exporteer ik de HTML om in te laten laden, dus alles dat in de HTML komt te staan staat hier. Deze HTML hoort niet hardcoded in de App.js te staan, maar met componenten dynamisch ingeladen te worden.
Hier importeer ik de componenten die ik gebruik in mijn visualisatie:  
~~~js
import { BerryProvider } from "./providers/BerryContext";
import Menu from "./components/Menu";
import RadarChart from "./components/Radar";
~~~

Vervolgens kan ik deze componenten gebruiken om de HTML in te laden. Mijn App.js is nog wat slordig met veel hardcoded HTML, i.v.m. tijd tekort.  
~~~js
export default function App() {
  return (
    <BerryProvider>
      <div className="App">
        <Menu />
        <main>
          <h1></h1>
          <section>
            <article>
              <img src="/textlabel.svg" alt="label"/>
              <p>
                Firmness: <span id="firmness"></span>
              </p>
            </article>
            <article>
            <img src="/textlabel.svg" alt="label"/>
              <p>
                Growth time: <span id="growth"></span>
              </p>
            </article>
            <article>
            <img src="/textlabel.svg" alt="label"/>
              <p>
                Max harvest: <span id="harvest"></span>
              </p>
            </article>
            <article>
            <img src="/textlabel.svg" alt="label"/>
              <p>
                Size: <span id="size"></span>
              </p>
            </article>
            <article>
            <img src="/textlabel.svg" alt="label"/>
              <p>
                Smoothness: <span id="smoothness"></span>
              </p>
            </article>
            <article>
            <img src="/textlabel.svg" alt="label"/>
              <p>
                Soil dryness: <span id="dryness"></span>
              </p>
            </article>
          </section>
          <RadarChart />
        </main>
      </div>
    </BerryProvider>
  );
}
~~~

Alle HTML staat binnen de BerryProvider, omdat componenten alleen daar toegang hebben tot de data van de API. Deze data is opgehaald in de BerryProvider.jsx.

## BerryProvider.jsx
In dit component haal ik de data op uit de PokéAPI. De eerste link geeft de namen van de berries mee met een link naar de detailpagina's van die berries. 
 
In de fetch haal ik deze links op, loop ik erdoorheen en haal ik van elke berry de data op in een array. Vervolgens exporteer ik deze data om in de andere componenten toe te passen.

~~~js
import { createContext, useState, useEffect } from "react";

const BerryContext = createContext(null);

export const BerryProvider = ({ children }) => {
  const [json, setJson] = useState(null);

  useEffect(() => {
    fetch("https://pokeapi.co/api/v2/berry/")
      .then((BerryData) => BerryData.json())
      .then((data) => {
        return Object.values(data.results).map((result) => {
          return fetch(result.url)
            .then((BerryData) => BerryData.json())
            .then((data) => {
              return data;
            });
        });
      })
      .then((allPromises) => {
        Promise.all(allPromises).then((allData) => {
          setJson(allData);
        });
      });
  }, []);
  return <BerryContext.Provider value={json}>{children}</BerryContext.Provider>;
};

export default BerryContext;
~~~

## Menu.jsx & Button.jsx
In Button.jsx haal ik de data op uit BerryProvider en loop ik hier doorheen om per berry een knop aan te maken met de naam van de berry en de juiste afbeelding. De if-statement was bedoelt om een probleem op te lossen waarbij de .map() al werd uitgevoerd terwijl er nog geen data was. De return in de if-statement moest een bericht meegeven zoals "Geen data in Berry.jsx!", maar dit bericht werd vervolgens elke keer voor een seconde weergegeven als ik de pagina refreshte. Daarom heb ik het veranderd naar "Loading...", zodat het minder stoort tijdens het refreshen.

~~~js
import { useContext, Fragment } from "react";
import BerryContext from "../providers/BerryContext";

const Name = () => {
  let data = useContext(BerryContext);
  if (!data) {
    return <h1>Loading...</h1>;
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
};

export default Name;
~~~

Ik importeer daarna de knoppen in Menu.jsx, waar ik dit in een `<nav>` zet. Dit component zie je terug in de App.js, waar ik hem inlaadt als een sidebar met knoppen.
~~~js
import Button from "./Button";

const Menu = () => {
  return (
    <>
      <nav>
        <Button />
      </nav>
    </>
  );
};

export default Menu;

~~~

De navigatieknoppen zijn nu ingeladen, dus nu moet de visualisatie nog gemaakt worden. Dit gebeurt in de Radar.js.

## Radar.js
In dit bestand wordt grotendeels D3 code gebruikt. Ik ga dit hier niet uitleggen aangezien dit niet bij de opdracht hoort, dus kun je via [deze link](https://github.com/MaylinnK/Frontend-Data/wiki/Code) de uitleg van de D3 code lezen van de Front-end Data opdracht. Wel zal ik uitleggen wat ik aan de code heb veranderd om het in React te draaien.

Ten eerste werken we nu met een framework, dus laadt ik D3 niet meer in met een `<script>` tag. Ik heb de D3 library geinstalleerd en vervolgens geimporteerd. Ook heb ik een hook gebruikt om de D3 chart te renderen (geschreven door Angelo).  
De data wordt nu uit de BerryContext gehaald om in de chart weer te geven.
~~~js
import useD3 from "../hooks/useD3";
import * as d3 from "d3";
import { useContext } from "react";
import BerryContext from "../providers/BerryContext";
~~~

Om de data in te laden heb ik `data = useContext(BerryContext);` gebruikt. Zo kan ik de data later gewoon aanroepen met 'data'.
Vervolgens ben ik begonnen met `const ref = useD3((svg) => {}` waar ik alle D3 code in heb gezet. Hiermee kan ik aan het einde van de D3 code een return schrijven waar ik de chart met die ref via de D3 hook render.  
~~~js
return (
    <div id="chart">
      <svg
        ref={ref}
      >
      </svg>
    </div>
  );
~~~

Daarna exporteer ik dit bestand en kan ik deze aanroepen in de App.js, waar hij de chart in de HTML rendert.