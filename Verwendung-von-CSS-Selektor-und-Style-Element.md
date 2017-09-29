Mit CSS lassen sich HTML-Elemente nach Belieben gestalten.  
Im vorherigen Beispiel wurde dies mit einem sogenannten `inline`-Stil gemacht, also die Anmutung direkt im Tag hinterlegt.  
Besser ist es allerdings die Struktur durch die HTML-Elemente und die Gestaltung durch CSS getrennt zu halten.  
Dies geht z.B. durch einen `style-Element` am Beginn des Dokuments. Innerhalb dieses Elements kommen dann die gewünschten `CSS-Selektoren`.   

### Lösung:

```html

<style>
  
  h2 {color: blue;}
  
</style>


<h2>CatPhotoApp</h2>

<p>Kitty ipsum dolor sit amet, shed everywhere shed everywhere stretching attack your ankles chase the red dot, hairball run catnip eat the grass sniff.</p>

```