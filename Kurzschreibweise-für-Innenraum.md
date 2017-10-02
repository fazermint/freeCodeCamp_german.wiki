Den Innenraum eines Elements kann man mit der Uhrzeigersinn-Schreibweise auch abkürzen. So muss nicht mehr für jede Seite die Bezeichnung verwendet werden, sondern nur noch `padding`. Anschließend werden die Wert (oben startend) im Uhrzeigersinn, hintereinander geschrieben. Also oben, rechts, unten, links.  
`padding: 30px 20px 20px 10px`.  


### Lösung:

```html

<style>
  .injected-text {
    margin-bottom: -25px;
    text-align: center;
  }

  .box {
    border-style: solid;
    border-color: black;
    border-width: 5px;
    text-align: center;
  }

  .yellow-box {
    background-color: yellow;
    padding: 20px 40px 20px 40px;
  }
  
  .red-box {
    background-color: red;
    padding: 20px 40px 20px 40px;
  }

  .green-box {
    background-color: green;
    padding: 40px 20px 20px 40px;
  }
</style>
<h5 class="injected-text">margin</h5>

<div class="box yellow-box">
  <h5 class="box red-box">padding</h5>
  <h5 class="box green-box">padding</h5>
</div>

```
