Normalerweise würden Anführungszeichen in einer Stringinitiierung dazu führen, dass der String an dieser Stelle beendet wird. Benötigt allerdings Anführungszeichen innerhalb des Strings, kann man dies durch den `backslash` `\` entgehen. 
Erscheint in einem String ein `\` wird das darauf folgende Zeichen als zum String zugehörig angesehen, und eine evtl. sonst vorhandene Funktion ignoriert.  


### Lösung:

```js
var myStr = "I am a \"double quoted\" string inside \"double quotes\".";
```
