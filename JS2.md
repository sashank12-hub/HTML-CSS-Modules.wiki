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
                        adding new element before a statement using insertBefore(newele,statement);
<!DOCTYPE html>
<html>
<body>

<p>Click the button to create some BR elements.</p>

<button onclick="myFunction()">Try it</button>

<p>When you click the button, a br element is inserted before each span element in div, causing an appropriate line break in the text below.</p>

<div id="myDIV">
  <span>Hello,</span>
  <span>My name is Bob.</span>
  <span>I live in Bobville.</span>
  <span>I am 45 years old.</span>
</div>

<script>
function myFunction() {
  // Get the div element with id="myDIV"
  var div = document.getElementById("myDIV"); 

  // Get all span elements inside of div
  var spans = div.getElementsByTagName("SPAN");  

  // Create a loop which will insert a br element before each span element in div, starting from the second span element
  var i;
  for (i = 1; i < spans.length; i++) {
    var newElem = document.createElement("BR");
    div.insertBefore(newElem, spans[i]);
  }
}
</script>

</body>
</html>

button
  var x = document.createElement("BUTTON");
  var t = document.createTextNode("Click me");
  x.appendChild(t);
  document.body.appendChild(x);
The following example displays product names but also associates each name with a product number:

<ul>
  <li><data value="21053">Cherry Tomato</data></li>
  <li><data value="21054">Beef Tomato</data></li>
  <li><data value="21055">Snack Tomato</data></li>
</ul>he <data> tag is used to add a machine-readable translation of a given content.

      create dynamic table
<!DOCTYPE html>
<html>
<head>
<style>
table, td {
  border: 1px solid black;
 // border-collapse:collapse;
}
</style>
</head>
<body>

<p>Click the button to create a TABLE, a TR and a TD element.</p>

<button onclick="myFunction()">Try it</button>

<script>
function myFunction() {
  var x = document.createElement("TABLE");
  x.setAttribute("id", "myTable");
  document.body.appendChild(x);

  var y = document.createElement("TR");
  y.setAttribute("id", "myTr");
  document.getElementById("myTable").appendChild(y);

  var z = document.createElement("TH");
  var t = document.createTextNode("hell");
  z.appendChild(t);
  document.getElementById("myTr").appendChild(z);
  var W = document.createElement("TD");
  var s = document.createTextNode("cell");
  W.appendChild(s);
  z.appendChild(W);
  
}
</script>

</body>
</html>





    create unorderedlist 
<!DOCTYPE html>
<html>
<style>
#myUL{
list-style-type:none;}
li{
width:10px;
border:1px solid red;}
</style>
<body>

<p>Click the button to create a UL and LI element.</p>

<button onclick="myFunction()">Try it</button>

<script>
function myFunction() {
  var x = document.createElement("UL");
  x.setAttribute("id", "myUL");
  document.body.appendChild(x);

  var y = document.createElement("LI");
  var t = document.createTextNode("Tea");
  y.appendChild(t);
  document.getElementById("myUL").appendChild(y);
}
</script>

</body>
</html>

