Wir kennen nun die drei unterschiedlichen Möglichkeiten ein Element anzusprechen.  
`$("tagname")`, `$(".class")`, `$("#id")`.  

In dieser Aufgabe wird jeweils nur 'eine' Klasse über jede Möglichkeit angesprochen. 

### Lösung:

```html

<script>
  $(document).ready(function() {
    $("button").addClass("animated");
    $(".btn").addClass("shake");
    $("#target1").addClass("btn-primary");
  });
</script>

```
