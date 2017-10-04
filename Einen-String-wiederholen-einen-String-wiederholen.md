Für die Lösung reicht die Verwendung von logischen Operatoren, sowie den gängigen Schleifen.


### Lösung:

```js

function repeatStringNumTimes(str, num) {
  
  var newStr = "";

  // Überprüfen ob 'num' eine positive Zahl ist
  if (num > 0) {
    
    // Loop so oft wie die Anzahl 'num'
    for (var i=0; i < num; i++) {
      
      // Für jeden Loop wird dem neuen String der Wert 'str' zugewiesen
      newStr += str;
    }
  } 
    else {
    
    // Im Fall das 'num' Null oder negativ ist wird der oben initialisierte leere String zurückgegeben
    return newStr;
  }
  
  return newStr;
}

repeatStringNumTimes("abc", 3);

```
