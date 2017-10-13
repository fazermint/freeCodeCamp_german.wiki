Mit `.appendTo()` lässt sich ein Element einem neuen Bereich zuordnen, bzw. in das Zielelement verschieben.  

In diesem Beispiel wird der Button `#target2` vom linken in den rechten Bereich verschoben.


### Lösung:

```html

<script>
  $(document).ready(function() {
    $("#target1").css("color", "red");
    $("#target1").prop("disabled", true);
    $("#target4").remove();
    $("#target2").appendTo("#right-well");
  });
</script>

```