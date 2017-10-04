Die Herausforderung hier, ist das wechseln zwischen Arrays und Strings, da die unterschiedlichen benötigten Methoden/Funktion nur auf die eine oder andere Objekt angewendet werden kann.

Zur Anwendung kommen:
* `string.prototype.split()`
* `string.prototype.replace()`
* `string.prototype.toLowerCase()`
* `string.prototype.toUpperCase()`
* `array.prototype.push()`
* `array.prototype.join()`


### Lösung:

```js

function titleCase(str) {
  
  // String wird in einen Array mit Kleinbuchstaben geändert
  var arr = str.toLowerCase().split(" ");
  
  // Initialisierung des Arrays, in den später die gewandelten Wörter geschrieben werden 
  var sentenceNewArr = []; 
  
  // Definition der Funktion, die die ersten Buchstaben der Wörter in Großbuchstaben wandelt 
  function bigFirstLetter(match) {
    
    var bigMatch = match.toUpperCase();
    
    return bigMatch;    
  }
  
  // Loop durch alle Wörter und Ersetzen des erten Buchstabens jedes Wortes durch einen Großbuchstaben
  for (var i=0; i < arr.length; i++) {
    
    var word = arr[i];
    
    var bigWord = word.replace(word.charAt(0), bigFirstLetter);
        
    // Die Wörter in Großbuchstaben werden in einem neue Array gesammelt
    sentenceNewArr.push(bigWord);
    
  }
  
  // Der Array mit den Wörtern in Großbuchstaben wird in einen String gewandelt
  var sentenceNewStr = sentenceNewArr.join(" ");
  
  return sentenceNewStr;
}

titleCase("I'm a little tea pot");

```

### Variante:

```js

function titleCase(str) {
  
  var str_low = str.toLowerCase(str); // alle Buchstaben klein machen
  var split_str = str_low.split(" "); // Wörter in ein Array separieren
  var new_str = "";
  var new_arr = [];
  for (var i=0; i<split_str.length; i++){   // den Satz durchlaufen
    var more_splitted = split_str[i].split(" ");    // jedes Wort in Buchstaben separieren
    var stringi = more_splitted.toString();          // Buchstaben als String wandeln
    var arrrr = stringi.split("");                   // wieder in Array wandeln
    var firstUp = arrrr[0].toUpperCase();            // erster Buchstabe groß machen
    var rest = arrrr.slice(1,arrrr.length);          // alles nach dem ersten Buchstaben separieren
    rest.unshift(firstUp);                           // großer Buchstabe als erstes in Rest-Array 
    var halfWay = rest.join("");                     // Wort-Array als String zusammenführen
    new_arr.push(halfWay);                           // Wort-String in neuen Satz-Array einfügen 

  }
  
  new_str = new_arr.join(" ");                      // Satz-Array in String wandeln
  return new_str;
}

titleCase("I'm a little tea pot");

```
