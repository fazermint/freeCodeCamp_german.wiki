sicher nicht der schönste und eleganteste Weg, aber er funktioniert ;-)

### Lösung

```js
function convertHTML(str) {
  // &colon;&rpar;
  
  var regX = /[&<>"']{1}/g;
  
  var matches = str.match(regX);

  if (matches !== null) {
    
    for (var i=0; i<matches.length; i++){

      str = str.replace(matches[i], function(){

        if (matches[i] === "&")
          return "&amp;";
        else if(matches[i] === "<")
          return "&lt;";
        else if(matches[i] === ">")
          return "&gt;";
        else if(matches[i] === "'")
          return "&apos;";
        else if(matches[i] === '"')
          return "&quot;";
        else
          return str;

      });
    }
    
  }
   
  return str;
}
```
