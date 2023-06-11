# Bouwen

In Miro hebben we met de klas een overzicht gemaakt van wat er allemaal hoort bij elke fase van de development lifecycle.

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/384c827e-44cb-4883-a06e-7b9e304db7d2)


## @support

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
Als de browser geen flexbox ondersteunt wordt er teruggevallen op float waardoor het logo alsnog recht in het scherm zal staan. De layout is voor zowel met als zonder flexbox bijna 100% hetzelfde.