Wie weiter unten zu sehen ist, führen hier auch mehrere Wege zum gleichen Ergebnis.  

Ein Knackpunkt hier ist allerdings die Verwendung der `arguments`. Wichtig zu wissen ist, dass diese zwar den Anschein machen ein Array zu sein, aber nicht dessen Funktionen besitzen. Im ersten Schritt müssen die `arguments` also in einen wirklichen Array umgewandelt werden. Hierzu gibt es [verschiedene Möglichkeiten](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/arguments).  
 


### Lösung:

```js

function destroyer(destroy) {
  // Initiieren und deklarieren der benötigten Variablen/Arrays 
  var destroyed = [];
  var seekArr = [];
  
  // Die an die Funktion übermittelten Argumente, die nicht als Parameter definiert sind, werden in einen Array gelesen
  for (var i = 1; i < arguments.length; i++) {
    
    seekArr.push(arguments[i]);
  } 
  
  // Aus dem übermittelten Array werden die gesuchten Elemente entfernt
  destroyed = destroy.filter(kick);
  
  function kick (element) {
    
    // Es wird überprüft, ob das Element des Arrays unter den gesuchten Elementen ist, falls nicht wird das Element zurück gegeben  
    if (seekArr.indexOf(element) == -1)
      return element;
    else
      return;    
  }
  
 return destroyed;  
}

destroyer([1, 2, 3, 1, 2, 3], 2, 3);

```

Variante:

```js

function destroyer(arr) {
  // Remove all the values
  // convert the arguments into an array
  var args = Array.prototype.slice.call(arguments);
  
  //define the targetstring as the first element of the arguments
  var string = args[0];
  
  //define a empty array for storeing the destroyed array 
  var destroy = [];
 
  //itarate throu the target string and filter the elements
  for (var i = 1; i < args.length; i++){
    destroy = string.filter(killer, args[i]);
    //swap the filtered array to the search string, else the string will still contain the elements from the beginning, because the filter doesn't update the filtered string
    string = destroy;
    
    
  }
  //check if the element and the argument are not the same
  function killer(value, thisArg){
    return value != this;
  }
  
  return string;
}

destroyer([1, 2, 3, 1, 2, 3], 2, 3);

```
