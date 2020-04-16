## Progressive enhancement

Progressive enhancement is het bouwen van een solide basis van de applicatie, die de gebruiker instaat maakt een applicatie vlekkeloos te gebruiken. Wanneer dit staat, is progressive enhancement de techniek om steeds verder te bouwen wanneer een gebruiker bepaalde technieken aan kan. Je begint bijvoorbeeld met een applicatie die 100% werkt met html. Wanneer een browser css aan kan, kun je de applicatie gebruiksvriendelijker maken door deze te stijlen. Mocht de browser ook nog javascript kunnen handelen, kun je de gebruikservaring verbeteren door extra features toevoegen die het voor de gebruiker leuker of makkelijker maken.

Mijn volledige uitwerking van de feature doormiddel van progressive enhancement kun je vinden onder [4. Progressive enhancement](https://github.com/SamSlotemaker/blok_tech/wiki/4.-Progressive-enhancement)

Dwyer, S. Progressive Enhancement: What It Is, And How To Use It? (2009). Geraadpleegd op 13 februari 2020
van https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/

## Higher order functions

Higher-order functions are functions that take other functions as arguments or return functions as their results. One of the great advantages of using higher order functions when we can is composition.

We can create smaller functions that only take care of one piece of logic. Then, we compose more complex functions by using different smaller functions.

This technique reduces bugs and makes our code easier to read and understand.
Een voorbeeld van composition is een stukje code van dev.to, waarin er gebruikt gemaakt wordt van de volgende array:

```
var grades = [
    {name: 'John', grade: 8, sex: 'M'},
    {name: 'Sarah', grade: 12, sex: 'F'}
]
```

Hier kun je dan het volgende mee doen:

```
let isBoy = student => student.sex === 'M'

let getBoys = grades => (
    grades.filter(isBoy)
)

let boysAverage = average(getBoys(grades)) 
```

Er wordt hier steeds gebruik gemaakt van een functie met een klein stukje logica die 1 taak heeft, en samen werkt met andere functies. Het is bij composition wel enorm belangrijk dat de input en outputs van de functies met elkaar matchen. 

In onze server en scripts maken we constant gebruik van higher order functions in de vorm van callbacks. 

```
.get('/find-match', findMatch)

function findMatch(req, res, next) {
     res.render('find-match.ejs', {
        data
      })
}
```

.get is in dit geval een functie, die als callback de functie findMatch meekrijgt. 

Dit is nog beter te zien wanneer je deze gebruikt als anonymous functie in het argument:

```
.get('/find-match', (req, res, next) => {
     res.render('find-match.ejs', {
        data
      })
} )

```

functies als map, en sort, op arrays, zijn ook voorbeelden van higher order functions. 

Cosset, D. Higher-order functions in Javascript. (2019). geraadpleegd op 13 februari 2020, van 
https://dev.to/damcosset/higher-order-functions-in-javascript-4j8b


## Looping
Looping is an easy way to do something multiple times. 

De drie belangrijkste loops die wij tegenkomen zijn de for- de while-, en de do-while loop. Een loop wordt doorlopen wanneer een gegeven conditie waar is. Wanneer we de exacte nummers van deze conditie weten, kunnen we een for loop gebruiken. Wanneer je wilt loopen totdat de conditie niet meer voldoet, gebruik je een while loop. Het verschil tussen een while en een do-while loop, is dat de actie altijd 1 keer uitgevoerd wordt bij een do-while, voordat de conditie gecheckt wordt. Een do-while runt dus altijd minimaal 1 keer. 

Een stukje code van een for loop die ik geschreven heb om een rubiks kubus te roteren, toont aan hoe krachtig loops kunnen zijn, als er meerdere lagen zijn:

```
	// rotate top layer, rotateX wordt aangeroepen tijdens het tekenen met degX als hoek.
	function rotateMid() {
		for (let i = 0; i < dimension; i++) {
			for (let j = 0; j < dimension; j++) {
					rubiks[1][i][j].degX += 10;
			}
		}
	}
```
de loop zal nu eerst 3 keer over j loopen, bij i=0, vervolgens loop je opnieuw 3 keer over j bij i=1, en zo voorts. Je kunt de loop zo ingewikkeld maken als nodig.

Een andere form van de for loopt, zijn de for..in en for..of. het verschil tussen beide is dat een for..in de property names returned, en een for..of loop de property values: 

```
const arr = [3, 5, 7];
arr.foo = 'hello';

for (let i in arr) {
   console.log(i); // logs "0", "1", "2", "foo"
}

for (let i of arr) {
   console.log(i); // logs 3, 5, 7
}
```

een voorbeeld van een for loop in mijn project tech code is: 

```
function fillImages() {
  for (let i = 0; i < images.length; i++) {
    let index = "imageUrl" + (i + 1);
    data[index] = images[i];
  }
}
```

Waar ik het data object vul met foto url's, die de server vervolgens kan renderen. 

dofactory. JavaScript Loops. (z.j.) Geraadpleegd op 13 februari 2020, van https://www.dofactory.com/tutorial/javascript-loops

MDN Contributers. Loops and iteration. (2020). geraadpleegd op 14 april 2020, van
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration

## Javascript scope
Een scope in javascript is de omgeving waarin een variabele leeft, en waarin deze te raadplegen is.

Er zijn twee soorten scopes in javascript:
### global scope
Global scope is waar je je bevindt wanneer je een programma begint te schrjiven. Een variabele die zich niet in een functie bevindt, zal zich in de global scope begeven. Deze variabele is vervolgens overal in het programma bereikbaar.
### local scope
Een local scope, of function scope, is de omgeving binnen een function. Een variabele die hierin gemaakt wordt zal alleen binnen deze functie leven. Dit zal ook betekenen dat 2 variabelen dezelfde naam kunnen hebben, wanneer deze in een andere functie leven. 
Bijvoorbeeld:
```
Function eerste() {
Let test  = 1;
Console.log(test)
}

Function tweede(){
Let test = 2;
Console.log(test)
}

Console.log(test)
```

De variabele test zal in de eerste functie gewoon 1 loggen, en in de tweede functie gewoon twee loggen. 

De laatste console.log zal echter een foutmelding geven, omdat deze variabele niet bestaat in de global scope. Dit zou opgelost kunnen worden door de variabele buiten de functies te raadplegen, en te veranderen binnen een functie. Het is echter bad practise om variabelen uit de global scope aan te passen binnen functies, een beter idee is om een nieuwe variabele te maken en deze te returnen. 
In ES6, is var vervangen door let en const. Let en const zijn keywords die het gebruik binnen local scopes supporten. 
Een goed voorbeeld hiervan, van codeburst, is: 
```
for(let i=0;i<10;i++){
console.log(i); //i is visible thus is logged in the console as 0,1,2,....,9
}
console.log(i); //throws an error as "i is not defined" because i is not visible
```

```
for(var i=0; i<10; i++){
console.log(i); //i is visible thus is logged in the console as 0,1,2,....,9
}
console.log(i); //i is visible here too. thus is logged as 10.
```

Variabelen kunnen wel altijd van buiten naar binnen gebruikt worden, maar niet andersom. 

Ahmed, H. Understanding Scope in JavaScript. (2017). Geraadpleegd op 13 april 2020, van
https://scotch.io/tutorials/understanding-scope-in-javascript


Bhanushali, K. Difference between let and var in Javascript. (2018). Geraadpleegd op 13 april 2020, van
https://codeburst.io/difference-between-let-and-var-in-javascript-537410b2d707

## Closure

een 'closure' is een combinatie van een functie die gebundeld is met zijn omgeving. Een closure geeft je toegang tot de scope van een omringende functie.  
Neem het voorbeeld:
```
function makeAdder(x) {
  return function(y) {
    return x + y;
  };
}

var add5 = makeAdder(5);
var add10 = makeAdder(10);

console.log(add5(2));  // 7
console.log(add10(2)); // 12
```
De eerste functie krijgt het argument x mee, en returned een nieuwe functie.
De functie die gereturned wordt, krijgt het argument Y, en returned vervolgens de waarde van x+y, waarbij x het getal is dat de eerste keer is meegegeven.

add5 en add10 zijn in dit geval closures, ze hebben dezelfde function body, maar slaan andere omgevingen op. In add5, x=5, en in add10, x=10.

Closures zijn handig wanneer je data wilt associëren met een functie die de data gebruikt. 

MDN Contributers. Closures. (2020). Geraadpleegd op 4 april 2020, van
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

## Hoisting

Functies en variabelen zijn hoisted in JavaScript. Hoisting is het gedrag in JavaScript waarbij declaraties naar het begin van een scope verplaatst worden (globale scope of de scope van de huidige functie).

Dit betekent dat men een functie of een variabele kan gebruiken voordat deze gedeclareerd is. Met andere woorden: een functie of een variabele kan gedeclareerd worden nadat ze al is gebruikt.

Variabele declaraties worden daarnaast verwerkt voordat er code uitgevoerd wordt. 

Echter, zal een niet gedeclareerde variabele niet bestaat totdat de code die deze assignt wordt uitgevoerd. Wanneer je deze vervolgens een waarde geeft, wordt hiervan een globale variabele gemaakt. Dit betekent, dat alle niet gedeclareerde variabelen, globaal zijn.

voorbeeld: 

```
function voorbeeld(){
naam = "sam";
}

voorbeeld()

console.log(naam) //dit zal gewoon de naam sam printen, ookal zou je verwachten dat de variabele in voorbeeld gehoist wordt en in deze scope blijft
```

```
function voorbeeld(){
var naam = "sam";
}

voorbeeld()

console.log(naam)/naam zal nu undefined zijn, omdat deze gedeclareerd wordt in voorbeeld, en aan de top van deze scope gehoist wordt. 
```

MDN Contributers. Hoisting. (2019) Geraadpleegd op 4 april 2020, van https://developer.mozilla.org/nl/docs/Glossary/Hoisting

Wakio, M. Understanding Hoisting in JavaScript. (2017). Geraadpleegd op 4 april 2020, van
https://scotch.io/tutorials/understanding-hoisting-in-javascript

## Prototyping
Wanneer een functie wordt gemaakt in javascript, voegt javascript een prototype object toe. Je kunt deze raadplegen met FunctionNaam.prototype. Je kunt zelf properties en methods toevoegen aan prototype, omdat dit een object is. Ieder object dat vervolgens gecreëerd worden door middel van de constructor functie, zullen deze properties en methods delen. 

Gezien deze code, van medium: 

```
function Human(firstName, lastName) {
	this.firstName = firstName,
	this.lastName = lastName,
	this.fullName = function() {
		return this.firstName + " " + this.lastName;
	}
}
var person1 = new Human("Virat", "Kohli");
var person2 = new Human("Sachin", "Tendulkar");
```

Worden er nu twee personen gemaakt, doormiddel van de constructor functie. Echter, zullen deze nu beide alle properties en methods delen. Er wordt in het geheugen dus twee keer een functie aangemaakt genaamd last fullname, die verwijst naar het parent object. Dit neemt onnodig veel ruimte in beslag op het geheugen. 

Dit is op te lossen met prototypes. Een constructor functie heeft een prototype property die verwijst naar het prototype object. Dit object heeft vervolgens weer een constructor property die verwijst naar de constructor functie. 
Willen we het prototype property raadplegen van de Human constructor functie, doen we dit met Human.prototype.

Zou je het prototype property van person1 en human vergelijken, zul je zien dat deze naar exact dezelfde locatie wijzen. Dit geldt ook voor person2 en human, of person1 en person2. 

Dit betekent dat we properties en methods toe kunnen voegen aan dit prototype object, en dat deze gedeeld zullen worden tussen alle objecten die gemaakt zijn met dezelfde constructor functie. 

Wanneer je een prototype wil raadplegen met bijvoorbeeld human.name, checkt javascript of het property bestaat in het object. Als dit niet het geval is, dus wanneer deze zich in het prototype object bevindt, zal javascript door blijven zoeken totdat er geen prototype object meer over is. Hierna zal de output undefined zijn. 

Stel, human heeft een prototype property waar naam = "sam". 
dan zal person1.name, sam loggen.
Zou je nu: person1.name = "Niet meer Sam" definieren, dan zal person.name geen Sam meer loggen, omdat Javascript eerst binnen de object properties zal zoeken. 
person2.name zal wel gewoon nog steeds sam loggen. 


Mishra, R. Prototypes in JavaScript. (2017). Geraadpleegd op 4 april 2020, van
https://medium.com/better-programming/prototypes-in-javascript-5bba2990e04b
