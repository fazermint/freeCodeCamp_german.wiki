Die Schriftgröße kann mit der CSS Eigenschaft `font-size` verändert werden.  

### Lösung:

Für die Lösung muss keine zusätzliche Klasse kreiert werden. Es genügt die Verwendung des `<p>`-Tag, somit wird die Schriftgröße allen p-Elementen zugewiesen, unabhängig von einer Klasse.

```html

<style>
  
  .red-text {
    color: red;
  }
  
  p {
    font-size: 16px;
  }
  
</style>


<h2 class="red-text">CatPhotoApp</h2>

<p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>

<p>Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.</p>

```
