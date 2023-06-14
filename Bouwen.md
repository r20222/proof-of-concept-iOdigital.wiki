# Bouwen

In Miro hebben we met de klas een overzicht gemaakt van wat er allemaal hoort bij elke fase van de development lifecycle.

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/384c827e-44cb-4883-a06e-7b9e304db7d2)


## @support (progressive enhancement)

Tijdens de CSS Days heb ik geleerd over het gebruik van @support. Het leek mij leuk om hier gelijk mee te gaan oefenen. Door @support te gebruiken hou ik gelijk rekening met mensen die nog een hele oude browser hebben. Door dit te gebruiken ben ik bezig met progressive enhancement toe te passen. In mijn geval heb ik het gebruikt voor flexbox. Bekijk de onderstaande code.

```CSS
.flexbox-svg-container{
    float:right;
}
.name{
    clear:right;
    margin-top:1rem;
}
@supports (display: flex) {
    .flexbox-svg-container{
        display:flex;
        justify-content: end;
        float:none;
    }
    .name{
        clear:none;
        margin-top:0;
    }
  }
```

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/0daf0283-38f8-48af-abb0-94e0d200b863)

Als de browser geen flexbox ondersteunt wordt er teruggevallen op float waardoor het logo alsnog recht in het scherm zal staan. De layout is voor zowel met als zonder flexbox bijna 100% hetzelfde.

## Unix Time Stamp

In het Json bestand dat we hadden gekregen stond de volgende waarde: `"startDate": 1569839564,`. Ik snapte niet hoe dit een datum kon zijn. Ik vroeg het aan chatgpt en die heeft mij uitgelegd dat het om een unix time stamp gaat. Dit word altijd in seconde weergegeven. Het is het aantal seconden die zijn verstreken sinds 1 januari 1970. Omdat Javascript met miliseconden werkt moest ik het vermenigvuldigen met 1000. Daarna kon ik de correcte datum laten weergeven met `toDateString()`. Bekijk de onderstaande code:

```EJS
<% const timestamp = project.startDate %>
<% const date = new Date(timestamp * 1000); %>
        
  <section>
     <h4><%- project.role %> at <%- project.company %></h4>
     <h5><%= date.toDateString() %> - present</h5>
     <p>
       <%- project.description %>
     </p>
  </section>
```

Omdat ik eigenlijk alleen de maand en het jaar wilde laten weergeven heb ik de volgende code gebruikt. Ook hierbij heeft chatgpt mij geholpen:

```EJS
<% const timestamp = experience.startDate %>
<% const date = new Date(timestamp * 1000); %>

        <section>
            <h4><%- experience.role %> at <%- experience.company %></h4>
            <h5><%= date.toLocaleString('en-US', { month: 'long' }) %> <%= date.getFullYear() %></h5>
            <p>
                <%- experience.description %>
            </p>
        </section>
```

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/a2f33f5f-c4ef-4a29-844d-144fd887003d)

In deze code gebruikt ik `.toLocaleString('en-US', { month: 'long' })` om in het engels alleen de maand weer te geven. Ik gebruik `.getFullYear()` om het volledige jaartal weer te geven.

## text-decoration: underline; - border-bottom

Ik wilde graag de kopjes van elke article een underline geven, maar ik wilde een underline die net even iets langer is dan de text. Ik heb hier het antwoord gevonden: [stackoverflow](https://stackoverflow.com/questions/51521478/how-to-change-the-length-position-of-text-decorationunderline).
Ik heb nu gewoon een border-bottom gegeven. Bekijk de onderstaande code:

```CSS
article > h3{
    border-bottom: 2px solid #68B0AB;
    width:50%;
}
```

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/c6a80721-4bde-4115-aef9-6239df25e798)


## Hele json weergeven op pagina

Het kan zijn dat je bijvoorbeeld even wilt testen of de route goed is naar de json, en je de data kan ophalen. Met de volgende code kan je het hele bestand laten letterlijk laten weergeven:

```EJS
<!-- de code hieronder geeft de hele json weer -->
<h2>JSON Data:</h2>
<pre><%= JSON.stringify(data, null, 2) %></pre>
```

## text-wrap:balance

Op de CSS days heb ik geleerd over `text-wrap:balance`. Dankzij deze nieuwe property en value kan je text netjes gelijk aan elkaar uitlijnen. Hierdoor is het makkelijker te lezen en kan het er mooier uitzien.

## prefers-dark-mode

Mensen die als standaard instelling dark mode hebben ingeschakeld in de browser krijgen vanaf nu ook een echte darkmode te zien. Dit kan dankzij de volgende CSS code:

```CSS
/* light mode  & dark mode */
:root{
    --body-background: #FAF3DD;
    --header-border-bottom: #68B0AB;
    --iO-logo-green:#4A7C59;
    --text-color: black;
  }
  
@media (prefers-color-scheme:dark){
    :root{
        --body-background: #040F16;
        --header-border-bottom: #0094C6;
        --iO-logo-green:#6FA27D;
        --text-color: #FAF3DD;
    }
}
```

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/d02fd5af-172b-40c7-9a9d-39c0f611c588)


## details & summary (progressive enhanced)

Het leek mij echt een goed idee om elk kopje te kunnen in en uitklappen, dat maak het denk ik overzichtelijker. Ik wist niet goed welke code ik hier het beste voor kon gebruiken. De docent wist dat ik hier het beste de `<details>` en `<summary>` html tags voor kan gebruiken. Dit is echt perfect, precies wat ik wilde maken en helemaal zonder javascript, dus goed progressive enhanced. Bekijk de volgende code:

```EJS
<details open>
    <summary>Introduction</summary>
    <p>
        <%- data.introduction %>
    </p>
</details>
```
![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/91cfd565-1f09-4924-8f41-af7d6b706429)

[w3schools](https://www.w3schools.com/TAGS/tryit.asp?filename=tryhtml5_details)
[Hoe ik de marker heb weggehaald](https://stackoverflow.com/questions/60829427/how-to-remove-the-arrow-on-the-side-of-the-summary-element)

## prefers reduced motion (accessibility)

Ik had op de CSS dagen geleerd over reduced motion toevoegen voor mensen die niet houden van bewegingen op het scherm. Daarom heb ik de volgende code toegevoegd en gelijk getest of het werkt door in de instellingen van mijn computer reduced motion aan te zetten. Bekijk de volgende CSS code:

```CSS
@media (prefers-reduced-motion) {
        .skills-animation, .skills-animation-container{
            display:none;
        }
    }
```

Als ik gewoon de animaties aan het staan zie ik het volgende, met de skills die naar links bewegen:

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/155d2c10-2294-47fa-9398-ec2602e6e2e8)

Als de reduced emotion aan staat, door het volgende knopje om te zetten in mijn computer:

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/25580782-af99-462c-8592-1d9abcf866ca)

Dan is de hele animatie weg:

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/ec6629da-cc84-4ffa-80e9-1e99f32ea2e2)

[Bron die ik heb gebruikt om dit te maken](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)

## favicon

Ik wilde een favicon toevoegen. Ik heb dit gedaan met de volgende code:

```EJS
 <link rel="icon" type="image/x-icon" href="/favicon.ico">
```

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/b6a85a40-a24c-4a75-958e-3d929ac174f7)

de bron die ik heb gebruikt: [w3schools](https://www.w3schools.com/howto/howto_html_favicon.asp)
