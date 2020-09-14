                DOM ELEMENTS CREATION
ANCHOR TAG
<button onclick="myFunction()">Try it</button>

<script>
function myFunction() {
  var x = document.createElement("A");
  var t = document.createTextNode("Tutorials");
  x.setAttribute("href", "https://www.w3schools.com");
  x.appendChild(t);
  document.body.appendChild(x);
}
</script>
AREA TAG
function myFunction() {
  var x = document.createElement("AREA");
  x.setAttribute("href", "venus.htm");
  x.setAttribute("shape", "circle");
  x.setAttribute("coords", "124,58,8");
  document.getElementById("myMap").appendChild(x);

  document.getElementById("demo").innerHTML = "The AREA element was created, and you can now click on the venus area in the image.";
}
addresstag
function myFunction() {
  var x = document.createElement("ADDRESS");
  var t = document.createTextNode("Box 564, Disneyland, USA");
  x.appendChild(t);
  document.body.appendChild(x);
}
 var x = document.createElement("Aside");
