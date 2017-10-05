Bei der Verwendung der `.indexOf()` Funktion muss man darauf achten, was wir als Rückgabewert erhalten.  



### Lösung:

```js

function mutation(arr) {
  
  // Variablen initialisieren
  var target = arr[0].toLowerCase();
  var search = arr[1].toLowerCase();
  var count = 0;
  
  // Loop durch jeden Buchstaben des Suchelements und prüfen ob dieses im Zielelement vorhanden ist
  for (var i = 0; i < search.length; i++) {
   
    if (target.indexOf(search[i]) !== -1)
      
      // Wenn der Zählwert am Ende der Länge des Suchelements entspricht, wissen wir, dass jeder Buchstabe im Zielelement enthalten sein muss.
      count++;
    
    else
      
      continue;
  }
    
  // Prüfen ob der Zählwert der Länge des Suchelements entspricht 
  if (count == search.length)
    return true;
  
  else
    return false;
        
}

mutation(["hello", "hey"]);

```
