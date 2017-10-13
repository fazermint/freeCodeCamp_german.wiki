Mit der Funktion `.parent()` kann man das Eltern-Element des Zielelements ansprechen. Hierzu verwendet man wieder die Verkettung der Funktionen. Z.B. `$("target").parent().function()`.


### Lösung:

```html

<script>
  $(document).ready(function() {
    $("#target1").css("color", "red");
    $("#target1").prop("disabled", true);
    $("#target4").remove();
    $("#target2").appendTo("#right-well");
    $("#target5").clone().appendTo("#left-well");
    $("#target1").parent().css("background-color", "red");
  });
</script>

```
