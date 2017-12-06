


### Lösung
```js

function translatePigLatin(str) {

  // RegEx die nach Strings sucht die mit aeiou beginnen
  var regV = /^[aeiou]/;
  // RegEx die nach Strings sucht die NICHT mit aeiou beginnen
  var regC = /^[^aeiou]/;
  var ayer = "";
  var pigStr;
  
  // Es wird geprüft, ob der String mit aeiou beginnt, falls ja wird dieser in einen Array gewandelt und am Ende "way" hinzugefügt, anschließend wieder zurück in einen String gewandelt und zurückgegeben
  if(regV.test(str)){
    pigStr = str.split("");
    pigStr.push("way");
    return pigStr.join("");
    
    // Test ob String mit Konsonannt beginnt, falls ja wird dieser aus dem Array entfernt und an die Variable ayer übergeben
  } else if (regC.test(str)){
      pigStr = str.split("");
      ayer = pigStr.shift();
      
      // zusätzicher Test, ob der Zweite Buchstabe auch noch mal ein Konsonnant ist
      if (regC.test(pigStr.join(""))) {
        ayer += pigStr.shift();

      }
      
      // Das "ay" wird den Konsonannten angefügt und anschließend dem Array am Ende angehängt und als vereinigter String zurückgegeben
      ayer += "ay";
      
      pigStr.push(ayer);
      return pigStr.join("");
      
  }
  
  
}
```
