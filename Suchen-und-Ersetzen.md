### Lösung

```js
function myReplace(str, before, after) {
  
  var regXcL = /[A-Z]/;
  var bigL = "";
  
  // Überprüfe ob der erste Buchstabe in before groß ist, falls ja mach den ersten Buchsten in after groß und ersetzte ihn mit dem aktuellen kleinen Buchstaben
  if (before[0].match(regXcL)){
    bigL = after[0].toUpperCase(); 
    after = after.replace(after[0], bigL);
  }
  
  // ersetzte before mit after und gib den geänderten String zurück
  return str.replace(before, after);
}
```