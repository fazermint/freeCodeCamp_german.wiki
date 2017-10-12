In den Daten ist ein `imageLink` vorhanden, der als Wert eine URL mit einem Katzenfoto besitzt. Wir können also mit einem `<img>` und den Daten ein Bild auf der Seite darstellen lassen.


### Lösung:


```html

<script>
  $(document).ready(function() {

    $("#getMessage").on("click", function() {
      $.getJSON("/json/cats.json", function(json) {

        var html = "";

        json.forEach(function(val) {

          html += "<div class = 'cat'>";

          html += "<img src = '" + val.imageLink + "' " + "alt='" + val.altText + "'>";

          html += "</div>";

        });

        $(".message").html(html);

      });
    });
  });
</script>

```
