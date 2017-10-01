Durch CSS-Klassen können die selben Stile unterschiedlichen Elementen zugewiesen werden.  
Die Klasse wird direkt in den Tag des Elements geschrieben `<p class="red-text">Hier kommt der Text</p>`.  
Der eigentliche Stil wird im `<style>` definiert:

```html

<style>
  .red-text {
    color: red;
  }
</style>

```

Wichtig ist hier, dass die Klasse hier einen Punkt am Anfang stehen hat.

### Lösung:

```html

<style>
  .red-text {
    color: red;
  }
</style>

<h2 class="red-text">CatPhotoApp</h2>

<p>Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>

```
