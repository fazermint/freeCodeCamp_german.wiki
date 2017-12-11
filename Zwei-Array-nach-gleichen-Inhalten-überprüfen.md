### Lösung
```js
function diffArray(arr1, arr2) {
  var newArr = [];
  // Same, same; but different.
  
  // Schleife durch den Array1 und überprüfen ob der Wert in Array2 vorkommt. Falls nicht, dem neuen Array zufügen
  for (var i=0; i<arr1.length; i++) {
    
    if(arr2.indexOf(arr1[i]) === -1){
      
      newArr.push(arr1[i]);
    }
    
  }
  
  // Schleife durch den Array2 und überprüfen ob einer der Werte nicht in Array1 vorkommt und dem neuen Array zufügen
  for (var j=0; j<arr2.length; j++){
    
    if(arr1.indexOf(arr2[j]) === -1){
      
      newArr.push(arr2[j]);
    }
  }
  
  return newArr;
}
```
