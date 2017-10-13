Elemente können über ihre Klasse angesprochen werden, indem in der Funktion, quasi wie bei CSS, der Name mit einem vorangestellten `.` verwendet wird. Also z.B. `$(".class")`.



### Lösung:

```html

<script>
  $(document).ready(function() {
    $("button").addClass("animated bounce");
    $(".well").addClass("animated shake");
    $(".text-primary").addClass("animated shake");
  });
</script>

```
