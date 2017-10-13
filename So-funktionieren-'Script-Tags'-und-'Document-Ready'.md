Die nächsten Übungen und Aufgaben dienen dazu, einen ersten Einblick in jQuery zu bieten. jQuery ist eine der bekanntesten und beliebtesten Javascript Bibliotheken und ermöglicht einen einfachen Einstieg, gerade wenn es um Interaktionen auf Webseiten geht. Javascript selbst wird ausführlich an späterer Stelle behandelt.  

Wenn Javascript, bzw. jQuery direkt auf der Seite implementiert wird, werden sogannte 'Script-Tags' benötigt, diese ähneln einem normalen HTML-Element und sehen so aus: `<script></script>`.
Grundsätzlich geht der Browser davon aus, dass alles zwischen den Script-Tags javascript-Code ist, und wird es entsprechend beim Aufbau der Seite interpretieren.  

Bei der Verwendung von jQuery wird der Code innerhalb der Script-Tags nochmal in eine spezielle Funktion geschrieben.
```js
  $(document).ready(function(){
    
  });
```
Diese besagt nichts anderes, als dass der Browser mit dem Ausführen warten soll, bis das gesamte Dokument geladen ist.  
Das ist insofern wichtig, dass der Browser nicht javascript-Code lädt bevor er Verwendung findet, da sonst die Funktion nicht mehr auf die Seite angewendet werden kann.

### Lösung:

```html

<script>
  
  $(document).ready(function(){
    
  });
  
</script>

```
