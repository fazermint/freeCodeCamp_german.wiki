In dieser Übung werden die JSON-Daten lesbar und formatiert in der Nachrichtenbox auf der Website ausgegeben.  
Wichtig ist hierfür die Funktion `.forEach()` mit der jedes einzelne Element angesprochen wird.  


### Lösung:

```html

<script>
  $(document).ready(function() {

    $("#getMessage").on("click", function() {     
      $.getJSON("/json/cats.json", function(json) {
        var html = "";       

        json.forEach(function(val) {
          var keys = Object.keys(val);

          html += "<div class = 'cat'>";
          keys.forEach(function(key) {
            html += "<strong>" + key + "</strong>: " + val[key] + "<br>";
          });
          html += "</div><br>";

        });
        $(".message").html(html);
      });
    });
  });
</script>

```

