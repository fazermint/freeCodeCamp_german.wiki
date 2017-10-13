Ähnlich zur vorangegangenen `.parent()`-Funktion, lassen sich mit der Funktion `.children()` die Kind-Elemente eines Elements ansprechen. Im Vergleich zum Eltern-Element, von dem es immer nur eines gibt, kann ein Element mehrere Kind-Elemente besitzen, auf die alle mit der Funktion zugegriffen wird.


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
  });
</script>

```
