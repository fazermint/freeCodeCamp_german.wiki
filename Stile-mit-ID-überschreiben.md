Stile die mit Klassen zugewiesen wurden, lassen sich mit Id überschreiben.  
Hierzu muss im HTML-Tag das `id`-Attribut vergeben werden und über den CSS-Stil mit `#idname` die gewünschten Eigenschaften zugewiesen werden.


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
  
  .blue-text {
    color: blue;
  }
  
  #orange-text {
    color: orange;
  }
  
</style>


<h1 id="orange-text" class="pink-text blue-text">Hello World!</h1>

```
