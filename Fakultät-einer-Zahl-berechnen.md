Für die Aufgaben werden zwei bekannte Schleifen benötigt.  
Sowohl `if ... else` als auch eine `for`.
Die `if ... else` wird benötigt um einen Sonderfall abzuprüfen, und mit der `for`-Schleife werden die einzelnen ab-, bzw. aufsteigenden Werte für die Multiplikation durchlaufen.  
Es genügt die Schleife nur bis zur '2' zu durchlaufen, da die letzte Multiplikation mit der '1' keine Änderung am Ergebnis hervorbringt.


### Lösung:

```js

function factorialize(num) {
  
  // Der Fall 0! muss separat überprüft werden und das Ergebnis 1 zurückgegeben werden
  
  if (num == 0) {
    
    num = 1;
        
  } else {
    
    // In allen andern Fällen erfolgt die normale Berechnung
    // Hier werden alle Werte von num bis 2 miteinander multipliziert
    
    for (var i = num - 1; i > 1; i--) {
    
      num *= i;    
    }
  }
  
  // Und am Ende der Wert num zurückgegeben
  
  return num;
}

factorialize(5);

```
