Auf die gleiche Weise, wie man mit jQuery Elementen Klassen zufügen kann, kann man diese auch entfernen. Hierfür gibt es die Funktion `.removeClass()`.  


### Lösung:

```html

<script>
  $(document).ready(function() {
    $("button").addClass("animated bounce");
    $(".well").addClass("animated shake");
    $("#target3").addClass("animated fadeOut");
    $("button").removeClass("btn-default");
  });
</script>

```

 