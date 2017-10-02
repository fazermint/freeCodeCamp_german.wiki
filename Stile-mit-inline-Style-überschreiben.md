In der Hierarchiestufe noch höher angesiedelt ist der `inline Style`, der direkt im HTML-Tag hinterlegt wird.  
Wir erinnern uns, dies war `<h1 style="color: black">`.  

In diesem Beispiel sehen wir, dass durch den inline Style sowohl die zugewiesenen Stile über die Klasse, also auch der über die Id zugewiesene Stil überschrieben werden.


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
    color: pink;
  }
  .blue-text {
    color: blue;
  }
</style>
<h1 id="orange-text" class="pink-text blue-text" style="color: white">Hello World!</h1>

```
