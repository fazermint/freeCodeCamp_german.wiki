### Lösung
```js
function spinalCase(str) {
  // "It's such a fine line between stupid, and clever."
  // --David St. Hubbins
  
  // RegEx: gesucht wird eine Zeichenfolge, die mit evtl. mit einem Großbuchstaben beginnt, gefolgt von einem oder mehreren Kleinbuchstaben, welche im Weiteren weder einen Großbuchstaben, Unterstrich, Leerzeichen oder Bindestrich haben darf
  
  var regX = /[A-Z]?[a-z]+[^A-Z_\s-]?/g;
  var lowMatch = "";
  var arr = [];
  
  // Es wird die replace Methode auf den String angewandt, und das gefundene Match zuerst in Kleinbuchstaben gewandelt und dann an den Hilfsarray übergeben in dem die Matches erstmal gesammelt werde
  
  str.replace(regX, function(match){
    lowMatch = match.toLowerCase();
    arr.push(lowMatch);
  });
  
  // Zurückgegeben wird ein String, aus den mit einem Bindestrich vereinigten Elementen des Hilfsarrays
  
  return arr.join("-");
}
```
