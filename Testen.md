# Testen

In Miro hebben we met de klas een overzicht gemaakt van wat er allemaal hoort bij elke fase van de development lifecycle.

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/cf86488e-11d2-4a58-b395-3fb74a8c3a3f)

## performance test lighthouse

De eerste performance test die ik deed kreeg een hele goede score, maar dat was nog voordat ik de functie compare en refine had toegevoegd. Nadat ik compare en refine had toegevoegd was de score flink gedaald helaas.

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/6dbc2639-e734-45f4-8e96-96786e8f6009)
![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/3650ea24-7e28-4d42-a518-5ec6acd4b402)
![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/bc135e17-c576-440b-9d4f-9be63c08f608)

Ik ben erachter gekomen dat mijn slechte performance komt door de lottiefiles die ik inlaad in de head. Als ik dit niet doe heb ik de volgende lighthouse performance score:

![image](https://github.com/r20222/proof-of-concept-iOdigital/assets/101579892/dd3ae2dc-0c6e-497c-a38a-6ce04cac6572)
