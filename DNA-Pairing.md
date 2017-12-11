

### Lösung
```js

function pairElement(str) {
  var DNA = [];
  var arr = str.split("");

  arr.forEach(function (element){
    if (element === "A"){
      DNA.push([element, "T"]);

    } else if (element === "T"){
      DNA.push([element, "A"]);
      
    } else if (element === "G"){
      DNA.push([element, "C"]);
      
    } else {
      DNA.push([element, "G"]);
      
    }   
  });
  
  return DNA;
}

```