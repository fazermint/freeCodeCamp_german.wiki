Wichtige Funktionen sind `.slice()` und `.push()`, sowie die richtige Verwendung der `for-Schleife`. Hier ist besonders darauf zu achten, dass die Schleife in der richtigen Schrittgröße durchlaufen wird.


### Lösung:

```js

function chunkArrayInGroups(arr, size) {
  
  // Neuen leeren Array initialisieren
  var newArr = [];
  
  // Loop durch den Array in Schritten der Größe 'size'
  for (var i=0; i<arr.length; i+=size) {
  
    // 'size'-große Stücke aus dem Array schneiden
    var chunk = arr.slice(i, i+size);
    
    // Die neuen Array-Stücke in einen neuen Array schreibe 
    newArr.push(chunk);    
  }
 
  return newArr;
}

chunkArrayInGroups(["a", "b", "c", "d"], 2);

```
