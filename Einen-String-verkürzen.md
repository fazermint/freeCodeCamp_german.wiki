Hilfreich für die Lösung sind `if ... else if` und `...slice()`.  
Unbedingt muss die Reihenfolge der `if` `else if` Ausdrücke, da diese von oben nach unten abgeprüft werden.


### Lösung:

```js

function truncateString(str, num) {
  
  var newStr = "";
  
  if (num <= 3) {
    newStr = str.slice(0, num);
    newStr += "...";
    
  }
  else if (str.length > num) {
    newStr = str.slice(0, num-3);
    newStr += "...";
    
  } 
  else if (str.length <= num) {
    newStr = str;
  }
    
  return newStr;
}

truncateString("A-tisket a-tasket A green and yellow basket", 11);

```
