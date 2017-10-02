Ziel dieses Beispiels ist aufzuzeigen, was passiert, wenn einem Element verschiedene Stile zugewiesen werden, und welcher Stil letztendlich die höchste Priorität hat.  
Im Ergebnis sehen wir, dass sich der Stil der Klasse gegenüber des vererbten Stils vom body-Element durchsetzt.  


### Lösung:

```html

<style>
  
  body {
    background-color: black;
    font-family: Monospace;
    color: green;
  }
  
  .pink-text {
    color: pink;
  }
  
</style>


<h1 class="pink-text">Hello World!</h1>

```
