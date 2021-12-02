# React
React is een veelgebruikte framework waarmee je dynamische UI's kunt bouwen. React werkt met componenten, dus een website is opgebouwd uit verschillende componenten. Elk component is een apart gedeelte van de website, zoals bijvoorbeeld de navigatie.  
Het voordeel hiervan is dat je niet één lang HTML/JS bestand hebt met alle content, maar dat het overzichtelijk is opgesplitst in onderdelen. Als je dus een aanpassing wilt maken aan één gedeelte van de website, dan kun je dit veel makkelijker terugvinden.  
Ook heb je het voordeel dat als er iets stuk gaat, dan gaat alleen dát onderdeel stuk en niet meteen de hele website.

## useEffect()
Met useEffect() kun je een functie meegeven die wordt geladen nadat de pagina is gerendert. Dit betekent dat je code eerst de pagina inlaadt en dan pas de functie in de useEffect() uitvoert.  
Je kunt dus met useEffect() een functie uitvoeren met de state variable of props van een bepaald component nadat de DOM gerendert is.

## useState()
Met useState kun je een state variable aanmaken.
~~~js
  import React, { useState } from 'react';

  function Example() {
    const [count, setCount] = useState(0);

    return (
      <div>
        <p>You clicked {count} times</p>
        <button onClick={() => setCount(count + 1)}>
         Click me
        </button>
      </div>
    );
  }
~~~
Hier wordt een state variable aangemaakt genaamt 'count'. Deze variabele kan aangepast worden met setCount(). Hier zie je dat count wordt aangepast met setCount(count + 1), dus elke keer als je op de knop klikt, telt de code +1 op bij de huidige waarde van count. Het voordeel van deze variabelen is dat ze niet verdwijnen als de functie afgemaakt is.

## Fragments
Met fragments kun je meerdere elementen in elkaar nesten in returns via React. Een voorbeeld hiervan uit mijn code is wanneer ik een `label` inlaadt met een `img` erin genest.  
~~~js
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

## useContext()
Met useContext() return je de waarde die je meegeeft. Ik heb dit gebruikt om de data in de laden in Button.jsx en Radar.js.  
`data = useContext(BerryContext);`  
Het voordeel aan useContext() is dat het de gegeven data update als het verandert.