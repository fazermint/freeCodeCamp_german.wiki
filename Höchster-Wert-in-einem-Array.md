Hier geht es in erster Linie um die Iterationsschritte durch die einzelnen Arrays.  



### Lösung:

```js

function largestOfFour(arr) {
  
  // benötigte Variablen definieren
  var largestStr = 0;
  var largestArr = [];
  
  // Loop durch den Array
  for (var i=0; i < arr.length; i++) {      
    
    // Loop durch den Unterarray
    for (var j=0; j < arr[i].length; j++) {
            
      // Test ob der nächste Wert im Array größer ist als der vorangegangene
      if (largestStr < arr[i][j]) {
        
        largestStr = arr[i][j];
        
      } else {
        
        continue;
      }
              
    }
    
    // Ein neuer Array in den der höchste gefundene Werte des Unterarrays geschrieben wird
    largestArr.push(largestStr);
    
    // Der Suchstring für den nächsten Wert muss wieder auf 'Null' gesetzt werden, sonst würde für den nächsten Suchlauf der zuletzt gefundene Wert verwendet werden 
    largestStr = 0;
 
  }
  
  return largestArr;
}

largestOfFour([[4, 5, 1, 3], [13, 27, 18, 26], [32, 35, 37, 39], [1000, 1001, 857, 1]]);

```
