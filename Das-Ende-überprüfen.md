Der Hauptunterschied von `...substring()` und `...substr()` ist, dass bei `.substring()` als Parameter ein Anfangs- und ein Endpunkt angegeben werden, und bei `.substr()` ein Anfangspunkt und die Zeichenlänge.  

Um mit `.substr()` die letzten Zeichen eines Strings zu bekommen, reicht es, wenn als Parameter ein negative Wert verwendet wird. D.h. mit '-1' wird das letzte Zeichen des Strings zurückgegeben, mit '-4' die letzten vier.  

Um mit `.substring()` die letzten Zeichen eines Strings zu bekommen, verwendet man als Parameter die `.length` Eigenschaft des Strings. Und als weiteren Wert die negative Anzahl der gewünschten Zeichen.


### Lösung:

Unter Verwendung von `string.prototype.substring()`

```js

function confirmEnding(str, target) {
  
  var testStr = str.substring(str.length - target.length);
  
  if (testStr == target) {
    
    return true;
  } 
    else {
    
      return false;
  }
}

confirmEnding("Bastian", "n");

```

Unter Verwendung von `string.prototype.substr()`

```js

function confirmEnding(str, target) {
  
  var testStr = str.substr(- target.length);
  
  if (testStr == target) {
    
    return true;
  } 
    else {
    
      return false;
  }
}

confirmEnding("Bastian", "n");

```
