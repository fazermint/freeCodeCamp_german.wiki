Die Lösung erschließt sich relativ schnell, wenn man die benötigten einzelnen Schritte betrachtet ...  

Im ersten Schritt muss der String in einen Array gewandelt werden, damit man die einzelnen Worte separat betrachten kann.
Dann muss mit Hilfe eines Loops jede Wortlänge betrachtet werden. Es ist nicht nötig jedes Wort mit jedem zu vergleichen. Es reicht wenn überprüft wird, ob das nächste Wort länger als eines der vorangegangenen ist. Ist dies der Fall muss dieses Wort, bzw. dessen Wert gespeichert werden.

Eine weitere hilfreiche Funktion, die ich für meine Lösung benötigt habe ist die '[]' bei Arrays, womit man einzelne Werte innerhalb eines Arrays ansprechen kann. Z.B. kann der dritte Wert in einem Array so `array[2]` angesprochen werden.

### Lösung:

```js

function findLongestWord(str) {
  
  // String in einen Array umwandeln
  var arr = str.split(' ');
  
  // Variable zum speichern des längsten Wertes inizieren
  var len = 0;
  
  // Loop durch alle Wörter des Arrays um das längste Wort zu finden
  for (var i = 0; i < arr.length; i++) {
    
    // Prüfen ob das nächste Wort länger ist
    if (len < arr[i].length) {
      
     // Wenn das Wort länger ist wird es in len gespeichert
     len = arr[i].length;
   
   // Wenn das Wort kürzer ist wird der Loop fortgesetzt 
   } else {
     
     continue;
   }
     
  }
  
  // Der Wert len, in dem jetzt der längste gefundene Wert gespeichert ist wird zurückgegeben
  return len;
}

findLongestWord("The quick brown fox jumped over the lazy dog");

```
