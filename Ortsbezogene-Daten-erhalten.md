Jeder Browser hat eine eingebaute `Navigator-Funktion`.  
Hierüber kann man den Längen- und Breitengrad des Nutzers herausbekommen, sofern dieser zustimmt.


### Lösung:

```html

<script>

  if (navigator.geolocation) {

    navigator.geolocation.getCurrentPosition(function(position) {
    
      $("#data").html("latitude: " + position.coords.latitude + "<br>longitude: " + position.coords.longitude);
  });
}
  
</script>

```
