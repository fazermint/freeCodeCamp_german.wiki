In dieser Aufgabe, soll sich durch drücken des Buttons, der Text im HTML-Element mit der Klasse `message` ändern.  


### Lösung:

```html

<script>
  $(document).ready(function() {
    $("#getMessage").on("click", function(){
      $(".message").html("Here is the message");
    });
  });
</script>

```