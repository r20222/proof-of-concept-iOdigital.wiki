# Testen

In Miro hebben we met de klas een overzicht gemaakt van wat er allemaal hoort bij elke fase van de development lifecycle.

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/cf86488e-11d2-4a58-b395-3fb74a8c3a3f)

## performance test lighthouse


### mobile performance

Hieronder is te zien dat mijn performance score niet zo goed is.

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/6dbc2639-e734-45f4-8e96-96786e8f6009)
![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/3650ea24-7e28-4d42-a518-5ec6acd4b402)
![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/bc135e17-c576-440b-9d4f-9be63c08f608)

Ik ben erachter gekomen dat mijn slechte performance komt door de lottiefiles die ik inlaad in de head. Als ik dit niet doe heb ik de volgende lighthouse performance score:

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/dd3ae2dc-0c6e-497c-a38a-6ce04cac6572)

### desktop performance

Met lottiefiles:

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/a45f11ea-5772-4a1d-8fa7-3be4f2732aa5)

Zonder lottiefiles:

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/0f66b936-0df5-45ab-909c-0412b08a43b9)


## Accessibility test

De lighthouse accessibility test die ik heb gedaan was helaas zonder succes, ik kreeg een vraagteken te zien:

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/b5b8471b-5e05-40c0-a645-765e8da918c5)

Ik weet niet precies wat de vraagteken betekend, ik ben er niet gerust op. Na wat onderzoek te doen lijkt het met de kleuren te maken te hebben, maar het is heel onduidelijk, en heb het helaas nog niet kunnen oplossen.

## Verschillende apparaten

Ik heb de webpagina getest op een aantal verschillende apparaten en browser. Op mijn eigen laptop met de browsers edge & chrome werk de webpagina zoals ik bedoeld heb. Helaas werkt het niet zoals bedoeld op de browser safari. Hier heeft mijn klasgenoot een issue van gemaakt met een screenshot erbij. 
[issue safari](https://github.com/r20222/proof-of-concept-iOdigital/issues/10).

Op het de mac van mijn andere klasgenoot heb ik ook getest op de browser safari waarbij het er wel aardig uitzag, maar waar de popover niet werkt waardoor de profiel foto er groot 2x op komt te staan.
![IMG_20230621_125222 4300](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/65f4c732-3232-48c6-9651-a7c4b1eb3ed4)

Dit heb ik niet op kunnen lossen met @support maar door het te controleren in javascript. Bekijk de onderstaande code:

```JS
elementSupportsAttribute("popover")

function elementSupportsAttribute(attribute) {
  var popover = document.querySelectorAll('#my-popover');

  popover.forEach(popover => {
    if (attribute in popover) {
      console.log(true);
  
    } else {
      console.log(false);
   popover.classList.add('popover-not-working')
    }
  })
};
```

Op m'n telefoon klopt het ook helaas nog niet helemaal, gelukkig heb ik wel het popover probleem kunnen oplossen, maar bij het laden op mijn telefoon komt het plaatje toch nog heel even tevoorschijn:

![Screenshot_20230621_151933_com duckduckgo mobile android 4299](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/a0d5789c-191f-48c5-a7ed-e1465cbdc3ed)

Ook klopt de tekst kleur in de skills animatie banner niet:
 
![Screenshot_20230621_151928_com duckduckgo mobile android 4298](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/d0fc26a6-00ac-41aa-b166-6f51d3b3d162)

