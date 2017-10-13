Anstatt, wie im vorherigen Beispiel, Elemente zu verschieben, lassen sich Elemente mit jQuery auch kopieren.  
Die Funktion `.clone()` kopiert das Element im ersten Schritt allerdings nur, wodurch man im zweiten Schritt noch die Funktion `.appendTo()` benötigt um die Kopie einzufügen. Man schreibt dies dann so `$("target").clone().appendTo("element")` dies nennt man Verkettung von Funktionen. Solche Verkettungen von Funktionen wird uns in jQuery noch häufiger begegnen.  


### Lösung:

```html

<script>
  $(document).ready(function() {
    $("#target1").css("color", "red");
    $("#target1").prop("disabled", true);
    $("#target4").remove();
    $("#target2").appendTo("#right-well");
    $("#target5").clone().appendTo("#left-well");
  });
</script>

```

