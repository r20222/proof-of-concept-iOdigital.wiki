# Integreren

In Miro hebben we met de klas een overzicht gemaakt van wat er allemaal hoort bij elke fase van de development lifecycle.

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/01ecc7c0-5be3-4b2b-a612-a0da868d253b)

## cyclic.sh

Datum: 11-6-2023

Het leek mij het handigste om de website te integreren op cyclic.sh. Het integreren lijkt goed te zijn gegaan, maar helaas krijg ik een error te zien:

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/b78b85bd-87f4-4989-bc47-4d5800bebdca)

Ik moet nog gaan uitzoeken hoe dit komt, want op mijn locale host werkt het prima.

Datum: 12-6-2023

Ik heb de error gefixt! Het kwam doordat ik het json bestand in het dotenv bestand had gezet. Door het uit de dotenv te halen is de error gefixt.

[live link](https://fuzzy-yak-life-jacket.cyclic.app/)