# PageObjects

PageObjects zijn het belangrijkste deel van dit project en misschien wel het meest bekende design pattern in de testautomatisering.

Iedereen heeft een eigen smaak in hoe hij/zij de PageObjecten graag opzet, dus dit is ook zeker niet de enige manier om ze te doen. 

## Waarom meerdere bestanden

C# heeft het concept van [partial classes](https://www.geeksforgeeks.org/partial-classes-in-c-sharp/) wij gebruiken die functionaliteit in dit project om een hele duidelijke scheiding aan te brengen in de drie onderdelen van een page object.

* Operations - Alle acties die op deze pagina uitgevoerd kunnen worden
* Element - Alle selenium webelementen die we op deze pagina nodig hebben
* Properties - De eigenschappen van deze pagina

