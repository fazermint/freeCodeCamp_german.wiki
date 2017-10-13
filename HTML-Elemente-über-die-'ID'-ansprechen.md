Elemente können auch über ihre ID angesprochen werden `$("#id")`.  


### Lösung:

```html

<script>
  $(document).ready(function() {
    $("button").addClass("animated bounce");
    $(".well").addClass("animated shake");
    $("#target3").addClass("animated fadeOut");
    $("#target6").addClass("animated fadeOut");
  });
</script>

```

