## Statische pagina bouwen

Ik begin met het bouwen van de statische HTML/CSS, zonder gebruik te maken van een template engine. Ik wil eerst de informatie faken, zodat ik straks een hou vast heb wanneer ik aan de backend kant kan beginnen. In mijn statische html maak ik een vraag waarin je uit twee images kan kiezen en deze kunt versturen met een formulier.

## backend begin (het pushen van het antwoord naar een object) 
De user kan de vraag nu invullen en wanneer er op de knop gedrukt wordt, pusht javascript de value naar een object.
 ### uitdaging 1: 
De gebruiker wordt nu verplicht om javascript te gebruiken, omdat er via javascript een variabele dient te veranderen doormiddel van click events. 
 ### uitdaging 2: 
De server kan niet bij de variable komen uit mijn script bestand, omdat de server de DOM elementen niet herkent. 

### Oplossing uitdaging 2: 
Ik heb een oplossing bedacht om de variable naar de server te sturen, doormiddel van een hidden input, die ingevuld wordt wanneer de gebruiker op een foto klikt. Idee van [https://stackoverflow.com/questions/4855430/how-can-i-send-a-variable-to-a-form-using-this-javascript-function](https://stackoverflow.com/questions/4855430/how-can-i-send-a-variable-to-a-form-using-this-javascript-function).
Dit lost echter niet het probleem op van een javascript loze browser. 

### Oplossing uitdaging 1: 
Hoewel bovenstaande oplossing een van mijn problemen oploste, wat dit geen geldige oplossing voor mijn concept, omdat dit niet samen ging met de javascript loze browser. Omdat het kiezen tussen foto's eigenlijk een radiobutton concept is, met een foto als knop, ben ik gaan zoeken naar hoe ik foto's kan gebruiken als radiobuttons. Het antwoord hierop heb ik gevonden op [https://stackoverflow.com/questions/17541614/use-images-instead-of-radio-buttons](https://stackoverflow.com/questions/17541614/use-images-instead-of-radio-buttons). 

De oplossing is het simpelweg verbergen van de radiobuttons, en de images in een label op te nemen samen met de radiobutton. De radiobuttons zijn ontzichtbaar, maar zijn in de html wel beschikbaar. Hierdoor wordt de ontzichtbare radiobutton geselecteerd bij het klikken op een label (de image). Hierdoor kan de value van de radiobutton met een post request naar de server gestuurd worden en is er dus geen javascript meer nodig. Via een css filter heb ik de afbeelden kunnen aanpassen op de active radio's zodat de gebruiker nog feedback ontvangt. 

## Geen verschillende routes
De gebruiker vult 3 vragen in, en wordt daarna doorgestuurd naar de pagina waarop deze zijn matches kan zien. Ik wil graag voorkomen dat er hiervoor 3 pagina's nodig waren; finding1.html, finding2.html en finding3.html. 

Allereerst ben ik gaan proberen of ik de pagina simpelweg opnieuw kon renderen, met een ander data object. Het data object veranderen was het probleem niet, maar de pagina renderde niet met andere foto's wanneer de server niet opnieuw opstartte. Daarna heb ik geprobeerd om de src van de afbeeldingen te veraderen, maar opnieuw lukte dit niet omdat de server niet bij de DOM van de html kan. Achteraf is dit denk ik ook niet de juiste oplossing, omdat er nu altijd maar 1 vraag in de html staat. Dit zou opnieuw betekenen dat de gebruiker zonder javascript niet alle vragen kan zien. 

Ik heb hulp gevraagd aan een ouderejaars student, Loc Nguyen, en hij vertelde me dat hij een zelfde situatie had in zijn inloggen/registreren in zijn project. Hij raadde me aan om te kijken naar progressive forms. Ik ben uitgekomen op
[https://www.w3schools.com/howto/howto_js_form_steps.asp](https://www.w3schools.com/howto/howto_js_form_steps.asp), een manier om een formulier helemaal beschikbaar te maken in de html, en doormiddel van javascript en css steeds een andere stap te tonen. Ik mijn html heb ik nu dus de drie vragen staan, waarbij javascript steeds 1 van de vragen laat zien. Op deze manier is het toegankelijk zonder scripts, en gebruiksvriendelijk wanneer javascript beschikbaar is. 

## Gebruikers matchen
Om gebruikers te matchen, wil ik gaan checken of de antwoorden van een gebruiker allemaal gelijk zijn aan die van een andere gebruiker. Hierdoor heb ik eerst een lijst nodig van andere gebruikers. Dit heb ik gedaan door simpelweg alle gebruikers te selecteren, die niet gelijk zijn aan de huidige gebruiker. 
```   collection.find({
        user: {
          $ne: req.session.user
        }  
      }).toArray(doneTwo);
```


Vervolgens heb ik er voor gekozen om een nieuwe array aan te maken, die gevuld wordt met alle gebruikers die dezelfde antwoorden gegeven hebben: 
```data.matches = [];
          for (let i = 0; i < useData.length; i++) {
            if (data.user.answerOne == useData[i].answerOne && data.user.answerTwo == useData[i].answerTwo &&
              data.user.answerThree == useData[i].answerThree) {
              data.matches.push(useData[i])
              console.log(`${useData[i].user} is toegevoegd aan matches`)
            }
          }
```

Op deze manier kan ik de data.matches weer gebruiken in mijn template engine, waar alle matches van de gebruiker getoond worden.

Om de gebruiker een stukje extra feedback te geven, heb ik er ook voor gekozen om de zelf gegeven antwoorden in de vorm van foto's te tonen boven de matches. 

## Geen random foto's
Allereerst had ik een module geschreven die een aantal random getallen en random url's verkreeg naar afbeeldingen. Later heb ik er voor gekozen om deze module niet meer te gebruiken, omdat dit later problemen op zou leveren met het matchen. Wanneer een vraag altijd random is, zal de server constant moeten bijhouden welke antwoord op welke exacte foto combinatie gegeven is. Ik heb er dus voor gekozen om de vragen nu voor iedere gebruiker het zelfde te maken. 

## Beschikbaar zonder css
Op het moment is de site nog niet erg overzichtelijk zonder css. Op mobiel zijn de foto's enorm groot, waardoor deze praktisch niet bruikbaar is. Ik heb er voor nu voor gekozen om de afbeeldingen om 100% width te zetten in de html, zodat deze nooit groter worden dan het element waar zij op dat moment in zitten. Voor de toekomst denk ik dat het slim is om een image srcset te gebruiken. Deze srcset is in staat om een ander formaat afbeelding te renderen wanneer de schermgrootte dit nodig heeft. van [https://www.woutervanderzee.nl/webdesign/srcset-sizes/](https://www.woutervanderzee.nl/webdesign/srcset-sizes/)