Mit jQuery lassen sich auch die Element-Eigenschaften ändern, die nicht-CSS sind.  
Dies ist z.B. bei Schaltern (Buttons) die Eigenschaft deaktiviert (disabled).  
Das heißt, wenn ein Button die Eigenschaft `disabled` besitzt, kann man ihn nicht mehr drücken.  
Diese Anweisungen werden mit der Funktion `.prop()` übergeben.

### Lösung:

```html

 <script>
  $(document).ready(function() {
    $("#target1").css("color", "red");
    $("#target1").prop("disabled", true);
  });
</script>

```
