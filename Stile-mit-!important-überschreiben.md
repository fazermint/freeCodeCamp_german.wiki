Um garantiert sicher zu gehen, dass der gewünschte Stil auch letztendlich in der Priorisierung ganz oben steht, kann dies durch die Ergänzung von `!important` hinter dem Eigenschaftswert erreicht werden.  
Dies ist z.B. hilfreich bei der Verwendung von CSS-Frameworks, um vorhandene Stile zu überschreiben.


### Lösung:

```html

<style>
  body {
    background-color: black;
    font-family: Monospace;
    color: green;
  }
  #orange-text {
    color: orange;
  }
  .pink-text {
    color: pink !important;
  }
  .blue-text {
    color: blue;
  }
</style>
<h1 id="orange-text" class="pink-text blue-text" style="color: white">Hello World!</h1>

```
