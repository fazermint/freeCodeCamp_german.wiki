Hierfür werden die beiden Funktionen `charCodeAt()` und `String.fromCharCode()` benötigt.  
Etwas ungewohnt ist, dass die Funktion `String.fromCharCode()` keine Funktion ist die an einem beliebigen String ausgeführt werden kann sondern immer nur in Verbindung mit `String.`.  
Ansonsten gilt es sich mit den Code-Werten der Buchstaben zu befassen und zu überlegen wie zu verfahren ist, wenn der Wert größer, bzw. kleiner als der gewünschte Bereich wird.


### Lösung:

```js

function rot13(str) { // LBH QVQ VG!
  var strChar ="";
  var newStr = "";
  
  // Loop durch den Ausgangsstring
  for (var i = 0; i < str.length; i++){
    
    // Wie lautetet das Zeichen/Buchstabe im Charcode (UTF-16)
    strChar = str.charCodeAt(i);    
    
    // A-Z sind die Zahlen 64-90, so muss je nach Buchstabe 13 dazu gezählt, bzw abgezogen werden. Alle weiteren Werte werden ignoriert
    if (strChar <= 90 && strChar >= 78)
      strChar = strChar-13;
    else if (strChar <= 77 && strChar >= 64)
      strChar = strChar+13;
    
    // Neuer String aus den geänderten Charcode-Zahlen, wieder zurück gewandelt in Buchstaben
    newStr += String.fromCharCode(strChar);    
  }

  return newStr;
}

// Change the inputs below to test
rot13("SERR PBQR PNZC");
rot13("LBH QVQ VG!");

```
