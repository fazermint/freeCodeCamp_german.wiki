Mit der Funktion `.html()` lässt sich jeder Inhalt des gewählten Elements ändern.  
Der gesamte bisherige Inhalt wird mit dem neuen ersetzt. Neben reinem Text können über die Funktion auch neue HTML-Elemente eingefügt werden.


### Lösung:

```html

<script>
  $(document).ready(function() {
    $("#target1").css("color", "red");
    $("#target4").html("<em>#target4</em>");
  });
</script>

```
