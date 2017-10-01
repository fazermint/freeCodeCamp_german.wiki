Ein Rahmen wird in CSS mit der Eigenschaft `border` definiert. Weitere Details des Rahmens können unter anderem mit `width`, `color` und `style` gestaltet werden.  

In dieser Aufgabe soll eine Klasse `thick-green-border` erstellt werden, welche einen 10px dicken, grünen, durchgehenden Rahmen definieren soll, und anschließend dem Katzenfoto zugewiesen wird.  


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

  .smaller-image {
    width: 100px;
  }
  
  .thick-green-border{
    border-color: green;
    border-width: 10px;
    border-style: solid;
  }
  
</style>

<h2 class="red-text">CatPhotoApp</h2>

<img class="smaller-image thick-green-border" src="https://bit.ly/fcc-relaxing-cat" alt="A cute orange cat lying on its back.">

<p class="red-text">Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>
<p class="red-text">Purr jump eat the grass rip the couch scratched sunbathe, shed everywhere rip the couch sleep in the sink fluffy fur catnip scratched.</p>

```
