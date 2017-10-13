Manchmal möchte man nicht alle Kind-Elemente auf einmal ansprechen, sondern nur ein paar ausgewählte.  
Hierfür kann man CSS-Selektoren verwenden, wie z.B. `target:nth-child()`.  
In diesem Fall ist bei der Elementauswahl der Selektor gleich mit anzugeben `$("target:nth-child(4)")` bevor die gewünschte Funktion angehängt wird.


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
    $("#right-well").children().css("color", "orange");
    $(".target:nth-child(2)").addClass("animated bounce");
  });
</script>

```
