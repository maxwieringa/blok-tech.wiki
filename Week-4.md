# MoSCoW & requirements

## Requirements

* Matches weergeven
* Matches sorteren
* Matches verwijderen
* Voorbeeld te zien krijgen als hover
* Favorieten

## MoSCoW

### Must have:

* Matches weergeven
* Matches verwijderen

### Should have:

* Matches sorteren

### Could have: 

* Voorbeeld te zien krijgen als hover
* Favorieten

# Technisch onderzoek

## Handige Packages

* Atom-beautify
* Atom-live-server
* ESLint
* Emmet

## Linting

### Wat is linting?

Met linten wordt er een code style aangehouden zodat je code schrijft op dezelfde manier. Hierdoor wordt je code consistent en makkelijker te begrijpen door andere mensen. Voor javascript hebt je onder andere JSLint, JSHint en ESLint waardoor je verschillende code styles kan aanhouden.

### Syntax en stylistic errors

Een syntax is de regels waar een taal aan moet houden. Wanneer je een syntax error maakt doe je dus iets wat niet volgens de regels van de taal gaat. Wanneer je een stylistic error maakt maak je een fout met de stijl van de code. Je kan bijvoorbeeld in javascript soms wel en soms niet een ';' gebruiken om een regel te sluiten. Dit is geen syntax error aangezien je geen ';' hoeft te gebruiken maar het is dan niet in dezelfde stijl.

Bron: [https://www.perforce.com/blog/qac/why-linting-important-and-how-use-lint-tools](https://www.perforce.com/blog/qac/why-linting-important-and-how-use-lint-tools)

## Code styles

Een code style zijn regels en richtlijnen waar je aan moet houden wanneer je code schrijft zodat je code consistent blijft en je niet dingen hoeft te gokken want je kan naar de style guide kijken.

### Airbnb

* Gebruikt inplaats van var, const en let om variabelen aan te geven.
* Maakt gebruik van camelcase.
* Functies maken ze aan in een variabel en geven de variabel een korte naam en de functie geven ze een langere meer beschrijvende naam.
* Declareren nooit een functie in een if, while, etc. maar declareren functies in een variabel.

### Google

* Gebruikt const en let voor variabelen.
* Package en methods namen gebruiken lower camel case en class namen gebruiken upper camel case.
* Functies krijgen een beschrijvende naam.

## Looping

The statements for loops provided in JavaScript are:

* for statement
* do...while statement
* while statement
* for...in statement
* for...of statement

### For statement

Een for loop blijft herhalen tot een beschreven conditie false terug geeft.

`for ([initialExpression]; [condition]; [incrementExpression])  
statement`

### Do...while statement

Een do...while loop blijft herhalen tot een beschreven conditie false terug geeft net zoals een for loop. Het verschil is dat de statement wordt uitgevoerd voordat de conditie gecheckt is.

`do
  statement
while (condition);`

### While statement 

Een while loop blijft de statement herhalen terwijl de conditie true terug geeft. Het verschil tussen do...while en while is dat bij een while loop de conditie eerst gecheckt wordt en daarna de statement uitgevoerd wanneer de conditie true terug geeft.

`while (condition)
  statement`

### For...in statement

### For...of statement

Bron: [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration)

## Higher order functions

Functions that operate on other functions, either by taking them as arguments or by returning them, are called higher-order functions.

Higher-order functions allow us to abstract over actions, not just values. They come in several forms. For example, we can have functions that create new functions.

Bron: [https://eloquentjavascript.net/05_higher_order.html](https://eloquentjavascript.net/05_higher_order.html)