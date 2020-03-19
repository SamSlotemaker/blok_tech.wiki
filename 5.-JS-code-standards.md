## Code standards

### Eslint

* Geen tabs, indentatatie zijn 4 spaties
* Dubbele quotes om strings
* gebruikt undefined nooit direct, check type of.
* operaters worden gescheiden met 1 spatie
* geen spaties tussen haakjes
* gebruik toevoegingen aan je comments als: TODO, HACK, XXX, FIXME, REVIEW
* gebruik var voor variabelen
* anoniem gebruik van functies kunnen objecten assignen of gebruikt worden in een andere functie
* Gebruik camelCase, begin met lowercase bij variable en met een hoofdletter bij een functie
* Constants worden in hoofdletters getypt
* Strict mode moet gebruikt worden in alle modules
* Gebruik haakjes om een comparison

### Google 

* Variabele worden gedeclareerd door middel van const of let. Var word niet gebruikt.
* Elke variabele declaratie declareert maar een variabele, let a = 1, b = 2; word niet gebruikt.
* Gebruikt Literal voor Objects ({} or {a: 0, b: 1, c: 2}).
* Arrays gebruiken komma's als er een line break is.
* Gebruikt single quotes '' in plaats van "".

### AirBnb

#### References

* use const for all your references avoid using var.

if you must reassign references use let instead of var.

#### Objects

* Use the literal syntax for object creation
* const item = {};

#### Arrays

* Use the literal syntax for array creation
* const item = [];

* Use array#push to add items to an array

* someStack.push('dsjfkdhf');

#### Strings
* gebruik enkele quotes voor stings ''

Ik ga er voor kiezen om Airbnb toe te passen in mijn project, omdat dit de style is waar ik nu ook al veelal mee werk en omdat dit simpelweg een enorm veel gebruikte style is in het bedrijfsleven. 