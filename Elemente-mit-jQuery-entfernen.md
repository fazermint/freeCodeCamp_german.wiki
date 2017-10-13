Mit der Funktion `.remove()` läßt sich das gewählte Element einfach entfernen.


### Lösung:

```html

<script>
  $(document).ready(function() {
    $("#target1").css("color", "red");
    $("#target1").prop("disabled", true);
    $("#target4").remove();
  });
</script>

```
