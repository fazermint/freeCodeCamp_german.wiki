Durch Verwendung der definierten CSS-Klasse kann man mehreren Elementen den selben Stil zuweisen.  
Hierzu bedarf es lediglich die Klasse im Tag zu ergänzen `<p class="der-Name-der-Klasse">Hier steht der Text</p>`.

### Lösung:

```html

<style>
  .red-text {
    color: red;
  }
</style>

<h2 class="red-text">CatPhotoApp</h2>

<p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>

```
