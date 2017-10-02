Um eine ungeordnete, oder unsortierte Liste zu erstellen werden in HTML zwei Elemente benötigt.  
Zum Einen das Element `<ul>` welches für _unordered List_ steht, und zum Anderen `<li>`, dass für _list item_ steht. Somit definiert das umschießende `<ul>` die ungeordnete Liste, und die einzelnen Punkte der Liste werden mit `<li>` ausgezeichnet.  

Hier soll nun eine Liste mit drei beliebigen Dingen erstellt werden.  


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

  .thick-green-border {
    border-color: green;
    border-width: 10px;
    border-style: solid;
    border-radius: 50%;
  }

  .smaller-image {
    width: 100px;
  }
</style>

<h2 class="red-text">CatPhotoApp</h2>

<p>Click here for <a href="#">cat photos</a>.</p>

<a href="#"><img class="smaller-image thick-green-border" src="https://bit.ly/fcc-relaxing-cat" alt="A cute orange cat lying on its back. "></a>

<ul>
  <li>Futter</li>
  <li>Milch</li>
  <li>Mäuse</li>
</ul>

```
 