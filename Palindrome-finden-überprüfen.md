Für die Lösung sind nicht nur die angegebenen Funktionen `string.prototype.replace()`und `string.prototype.toLowerCase()` nötig.
Weiterhin werden `RegExp` _Regular Expression_ benötigt, und bereits benutzte Funktionen wie `...split()`, `...reverse()` und `...join()`.  

Wenn wir die einzelnen Schritte betrachten, so wird der String zuerst einheitlich in Kleinbuchstaben gewandelt. So müssen wir im nächsten Schritt, wenn wir die zu löschenden Satzzeichen suchen, schon keine Großbuchstaben mehr beachten.  
Eine `Regular Expression` wird in Javascript in Schrägstriche geschrieben `/.../`. Hier rein kommt dann der Ausdruck, der die zu findenden Zeichen definiert. In diesem Beispiel wollen wir alle Zeichen finden, die kein Buchstabe oder Zahl sind. Da wir im ersten Schritt schon alle Buchstaben klein gemacht haben suchen wir also nur noch die Buchstaben `a-z` und die Zahlen `0-9`. Als `RegExp` wird dies in eckige Klammern geschrieben. Also `[a-z0-9]` da wir aber alle anderen Zeichen los werden wollen, müssen wir den Ausdruck durch ein vorangestelltes `^` negieren. Und damit auch der komplette Ausdruck durchsucht wird müssen wir am Ende noch ein `g` ergänzen, das für _global_ steht, sonst würde der Vorgang nach dem ersten Treffer abgebrochen werden.  
Zur Einfachheit haben wir hier die Methoden verkettet. Natürlich hätte man die diese auch hintereinander aufrufen können.  

Der zweite Schritt erfolgt analog der vorangegangenen Aufgabe.  

Am Ende müssen beide Strings nur noch verglichen, und je nachdem ein _true_ oder _false_ zurückgegeben werden.  
Da das if- und else-Statement **nur eine Zeile** zum ausführen haben, kann die geschweifte Klammer für den jeweiligen Block weggelassen werden.



### Lösung:

```js

function palindrome(str) {
  
  // Alles in Kleinbuchstaben wandeln, und die Zeichen, die weder Zahl noch Buchstabe sind, entfernen
  var checkStr = str.toLowerCase().replace(/[^a-z0-9]/g, '');
  
  // String invertieren, über die Bildung um Umkehrung in einen Array
  var revStr = checkStr.split('').reverse().join('');
  
  // Prüfen ob der String ohne Zahl und Buchstaben gleich dem invertierten String ist
  if (checkStr == revStr)
    return true;
  else
    return false;
}


palindrome("eye");

```