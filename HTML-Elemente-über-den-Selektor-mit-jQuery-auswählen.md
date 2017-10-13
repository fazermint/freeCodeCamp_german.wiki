Alle jQuery-Funktionen haben ein `$` am Anfang. Dieses besagt nichts anderes, als dass die folgende Funktion aus der jQuery-Bibliothek stammt.  
jQuery verwendet gerne Selektoren um HTML-Elemente anzusteuern, mit denen dann etwas getan wird.  

Zu Beachten ist, dass der Selektor in `""` doppelten Anführungszeichen stehen muss. Die einzelnen funktionieren hier nicht.

Weiterhin wurden die für die Ausführung benötigten Bibliotheken `jQuery` und `animate.css` bereits im Hintergrund zugefügt. Bei der Verwendung in einem eigenen Projekt müssen diese im `<head>` der Seite mit geladen werden.  

### Lösung:

```html

<script>
  
  $(document).ready(function() {
    
    $("button").addClass("animated bounce");
    
  });
  
</script>

```