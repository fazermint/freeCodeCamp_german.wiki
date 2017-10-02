Dieses Beispiel zeigt auf, dass bei gleichrangigem Stil (hier beide `class`) derjenige Stil priorisiert wird welcher in der Deklaration zuletzt genannt wird. D.h. die Liste mit der Anordnung der Stile wird von oben nach unten durchgegangen, wenn ein passender Stil gefunden wird, wird dieser vergeben, und sobald ein weiter gleichrangiger oder höherrangiger kommt überschrieben.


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
</style>


<h1 class="pink-text blue-text">Hello World!</h1>

```
