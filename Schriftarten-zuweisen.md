Durch die CSS-Eigenschaft `font-family` kann die Schriftart geändert werden.  
Hierdurch können relativ allgemeine Schriftstile wie z.B. serifenlos, mit serifen und monospace vergeben werden, als auch genau definierte Schriften, wie z.B. Roboto, Arial, etc.  

### Lösung:

In der Stilzuweisung muss bei `p` die `font-family` ergänzt werden.

```html

<style>

  .red-text {
    color: red;
  }

  p {
    font-size: 16px;
    font-family: Monospace;
  }

</style>

<h2 class="red-text">CatPhotoApp</h2>

<p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>
<p>Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.</p>