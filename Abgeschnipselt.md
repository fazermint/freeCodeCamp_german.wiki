Für diese Aufgabe genügt die richtige Anwendung der `.splice()` Funktion.  
Man muss nur aufpassen, da der Rückgabewert der Funktion die entfernten Elemente sind, wir aber genau diese nicht haben möchten.


### Lösung:

```js

function slasher(arr, howMany) {
  
  arr.splice(0, howMany);
  
  return arr;
}

slasher([1, 2, 3], 2);

```
