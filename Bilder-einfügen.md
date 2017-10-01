Bilder können mit Hilfe des `img`-Elements und dem Verweis auf die Quelle im `src`-Attribut in Webseiten eingebunden werden.   
Weiterhin sollten alle Bilder ein `alt`-Attribut besitzen, in dem eine kurze Beschreibung des Bildes steht. Dieses Attribut kommt zum Einsatz, wenn das Bild nicht angezeigt werden kann, oder zum Zweck die Barrierefreiheit der Seite zu optimieren, da Screenreader auf dieses Attribut zurückgreifen.  


### Lösung:

```html

<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">

<style>
  .red-text {
    color: red;
  }

  h2 {
    font-family: Lobster, Monospace;
  }

  p {
    font-size: 16px;
    font-family: Monospace;
  }
</style>

<h2 class="red-text">CatPhotoApp</h2>

<p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>
<p class="red-text">Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.</p>

<img src="https://bit.ly/fcc-relaxing-cat" alt="Katze die auf dem Ruecken liegt"/>

``` 
