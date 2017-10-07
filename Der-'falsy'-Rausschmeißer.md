Verwendung der `array.prototype.filter()`-Funktion.  
Es muss darauf geachtet werden, was von der Funktion zurück gegeben wird, sowie wie der `typeof`-Operator anzuwenden ist, um die gewünschten Filterkriterien zu erfüllen.


### Lösung:


```js

function bouncer(arr) {
  
  // Der Array wird nach allen Werten durchsucht, die genau einem String oder einer Zahl entsprechen
  var truthy = arr.filter(function(value){
    if (typeof(value) === 'string' || typeof(value) === 'number')
      return value;
    else
      return false;
  });

  return truthy;
}
bouncer([7, "ate", "", false, 9]);

```
