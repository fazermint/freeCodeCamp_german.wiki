Mit der Funktion `.css()` lässt sich mit jQuery direkt der CSS des gewählten Elements verändern.  
Hierzu werden in der Klammer die Eigenschaft und der Wert in Anführungszeichen geschrieben und mit einem Komma getrennt.
Z.B. `$("#target").css("color", "green")`.


### Lösung:

```html
<script>
  $(document).ready(function() {
    
    $("#target1").css("color", "red");
    
  });
</script>

```
