In erster Linie geht es in den nächsten Aufgaben darum, jQuery zu nutzen um über APIs mit AJAX Daten abzufragen und diese in HTML-Seiten einzubinden, und diese zu erneuern.  
Zu Beginn steht immer die `$(document).ready()`-Funktion, die mit dem Ausführen wartet, bis die Seite einmal komplett geladen ist und dann ausgeführt wird.  
In dieser Aufgabe geht es darum, in dieser Funktion einen `click event handler` zu implementieren.
```js
$("#getMessage").on("click", function(){...});
```

### Lösung:

```html

<script>
  $(document).ready(function() {
        
    $("#getMessage").on("click", function(){
      
    });
    
  });
</script>

```