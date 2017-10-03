Die Aufgabe lässt sich in drei Schritten lösen.

1. Den String in einen Array umwandeln
2. Den Array invertieren
3. Den Array zurück in einen String umwandeln

Hierfür reichen die drei angegebenen _methods_ aus.

Mit `string.prototype.split()` lässt sich ein beliebiger String in einen Array umwandeln. Als Parameter kann man einen `separator` angeben, nach dem gesucht wird, und nach dem der String im Array getrennt wird. Wird der `separator` weg gelassen, enthält der Array anschließend lediglich den gesamten String als ein Element.  
Wird als `separator` ein leerer String `("")` angegeben, wird ein Array, bestehend aus allen einzelnen Zeichen des Strings zurück gegeben. Dies wird zur Lösung der Aufgabe hier auch benötigt.  

Mit `array.prototype.reverse()` lässt sich die Reihenfolge eines Arrrays umkehren. Das erste Element steht danach also an letzter Stelle, und das letzte Element an erster.

Mit `array.prototype.join()` lässt sich ein Array in einen String umwandeln. Als Parameter kann man einen `separator`angeben, der beim Zusammenfügen der einzelnen Array-Werte als Trennzeichen mit eingefügt wird. Wird kein `separator` angegeben erfolgt standardmäßig die Trennung mit Komma.
Wird als `separator` ein leerer String `("")` angegeben, werden die Werte einfach aneinander gereiht. Da wir hier im Array die einzelnen Zeichen inklusive Leerzeichen haben, ist dies die passende Wahl zur Lösung der Aufgabe.  



### Lösung:

```js

function reverseString(str) {
  
  // String in einen Array umwandeln
  var arr = str.split("");
  
  // Reihenfolge des Arrays umkehren
  arr.reverse();
  
  // Array in einen String umwandeln
  str = arr.join("");
  
  return str;
}

reverseString("hello");

```