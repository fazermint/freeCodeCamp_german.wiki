Wichtig ist hier, dass bei der Verwendung der `sort`-Funktion darauf geachtet wird, dass diese durch eine Vergleichsfunktion aufgerufen wird, da sonst die Werte nicht numerisch geordnet werden.


### Lösung:

```js

function getIndexToIns(arr, num) {
  
  // Ohne diese Funktion sortiert die sort-Funktion nicht richtig
  function compareNumbers(a, b){
    return a - b;
  }
  
  // Sortiert den Array dem Zahlenwert nach von klein bis groß
  arr.sort(compareNumbers);
  
  // Loop durch den Array um zu schauen, an welcher Stelle der Wert im Array zum ersten mal größer oder gleich des gesuchten Wertes ist  
  for (var i = 0; i < arr.length; i++){
     
    if (arr[i] >= num) {      
      return i;

      } else {
        continue;
    }
  }
  
  // Prüfen des Spezialfalls, dass kein Wert im Array größer ist, und der gesuchte Wert quasi am Ende angehängt wird
  if (arr[arr.length-1] < num) 
    return arr.length;
}

getIndexToIns([40, 60], 50);

```
