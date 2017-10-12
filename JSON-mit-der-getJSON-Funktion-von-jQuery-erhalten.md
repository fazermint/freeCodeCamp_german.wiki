Mit Hilfe von APIs (Application Programming Interfaces) können Computer miteinander kommunizieren.  
Viele Web-APIs nutzen das Format JSON um Daten untereinander auszutauschen.  
In diesem Beispiel erhalten wir als Ergebnis den reinen JSON-Code von der API zurück.


### Lösung:

```html

<script>

  $(document).ready(function() {
    $("#getMessage").on("click", function(){
      $.getJSON("/json/cats.json", function(json) {
        $(".message").html(JSON.stringify(json));
      });
    });
  });

</script>

```
