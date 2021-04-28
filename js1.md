console.log-normal display
alert-popup
prompt-to get input from popup
var can be anydatatype
operators: +,-,*,/,>,<,type of,



java script
.call..apply
typeof
numbers,strings,boolean,null,nan* * * 
const
dynamic programming> any dta data tpe
objetcs
+,-,*,/%,&&,//<=,>=&/
=,terniary operator
if
else if
for in
while
do while
switch
for of
Math.   ----
const obj1={
    street:'3rd lane',
    city:'vizag',
    zipcode:'530016'};function showAddress(obj1){
    for(key in obj){
        console.log(key,obj[key]);}}
    
***

function Address(street,city,zipcode){ 
    this.street=street;
    this.city=city;
    this.zipcode=zipcode;}
let address =new Address('a','b','v');
undefined
console.log(address);
template literals  --`` for exact
in template laterals use 'gssh ${name} dhd`

various string functions
const numb=[5,6];
numbers.push(1,2);--5,6,1,2
numbers.unshift(3,4);--3,4,5,6,1,2
numbers.splice(2,0,'a',b');---start index,deletion if any,elements to add
console.log(numbers.indexof(1);
console.log(numbers.lastindexof(1));
console.log(numbers.includes(1));--true
const course =[
{id:1,:name:'a'},{id :2,name:'b'}];
const c=courese.find(function(course){return course.name=='a'});
console.log(c); --first mathod that matches is returned
pop
shift
splice--myarray.splice(index,no of elements to delete,elemen1,element2..for new elements adding);
c=first.concat(second);create new array c coancat f..and s..
c.slice(2,4)sarting include ending not
c.slice(2) -return all remove0,1
const c=[...first,...second];spread operator for concat
const number=[1,2,3];
const s=number.join(',');---gives--1,2,3 as  string 
numbesrs.sort();----
numbers.reverse();---both for numbers
if objects to be sorted thrn
courses.sort(function(a,b){
const namea=a.name.toLowerCase();
const nameb=b.name.toLowerCase();
if(namea<nameb)return -1;
if(namea>nameb)return 1;});
console.log(courses);
-----
const numbers=[1,2,3,4];
const positive=numbers.every(function(value) return value>=0;});
console.log(positive);
filtering array
const filtered =numbers.filter(function(value){return value>=0;});
gives filtered array as output
const sum=numbers.reduce(function(accumulator,currentvalue){return accumulator+currentvalue});
const output =move(numbers,0,1);---moving array elements
array,index,offset.
.split(',')
const c=countOccurences(numbers,1);
       =getMax(numbers)
functions---------------
let run =function functionname(){
wddfff};
run();---like object
arguments is keyword console.log(arguments); gives array og args
to give as many parameters as we want use rest parametr
function(discount,...prices){
}
--------

throw new Error('');
try{
}
catch(e){
alert(e);}------------
to define function of object outside object
const video={
title:'a''
play(){
console.log('')}};
video.stop=function(){
console.log('');
};----------------
tags array
this.tags.forEach(function(tag){console.log(tag);});

---------------------------------------------------------------------------------------------------------------------------------------



splice,slice,tolowercase();indexof("worldwar 2"),lastindexof
use slice(i,i+1) or anyelse usecharAt(i) to find char at i

we have seen using for loop and slicing combination to see if string matches next we used index of to see if it matches and then used if to replacee it
but directly we can use .replace("old","new") to replaxce in js to replace it once but if want to replace multipletimes text of old then use the syntax
.replace(/old/g,"new");math.ceil,math.floor,math.random,parseInt("89"),parseFloat("3.3") to convo string into values before operation


Number("23") to convert float or int to number
var name=124;
var method=name.tostring(); will give "124"
var method =name.tofixed(2) to limit no of digits to 2 after decimal
 var name= new Date();
name is date time and zone
cane use var alpha = name.get Day(); will give number from 0 to 6 whre 0 is sunday similarly can use getmonth,getdate,getsenconds,gethours,...similary use set date,time,montg,hours,seconds,minutes



                                        adding js with html
<a href="#" onclick="alert('hi')";>click</a>
As an HTML coder, you're familiar with the beginning and end of this markup, <a href=
and >Click</a>
But when the user clicks this link, it behaves differently than normal hyperlinks. Instead of
taking the user to another page, or to a named anchor on the same page, it displays an alert
saying "Hi".
you aren't allowed to nest double quotes within double quotes or single
quotes within single quotess. Since the entire JavaScript statement is enclosed in double
quotes, you have to enclose the alert message in single quotes.


But there's a problem with the markup above. <a href="#" tells the browser to reload
the page. This means that if the user has scrolled down to the link, the click, in addition to
running the JavaScript code, will scroll the page back to the top—an action you don't normally
want. I've included this flawed approach, using <a href="#", because you'll run into here and
there in other people's work, but you'll probably prefer this approach:
<a href="JavaScript:void(0)" onClick="alert('Hi');">Click</a>
Suppose that when the user clicks a button, an alert displays saying, "Hello world!"
Here's the code.
<input type="button" value="Click" onClick="alert('Hello world!');">




<img src="before-pic.jpg" onMouseover="src='after-pic.jpg'">


<h1 onMouseover="alert('Be sure to get your shopping done today.');">World Ends Tomorrow</h1>

Here's a JavaScript alternative to the preferred CSS color-change on hover.
<a href="index.html" onMouseover="this.style.color='green';">Home Page</a>

In the example we started with, the model's before-and-after pictures, the onMouseover
event handler replaces the "before" picture with the "after" picture when the user mouses over
the image. Normally, you'd want the image to revert to the original when the user mouses away
from the picture. So you'd combine the onMouseover event handler with the onMouseout event
handler.
<img src="before-pic.jpg" onMouseover="src='after-pic.jpg'"
onMouseout="src='before-pic.jpg'">
This markup handles both the onFocus and the onBlur events.
Email:<br>
<input type="text"  onFocus="this.style.backgroundColor='yellow';"
onBlur="this.style.backgroundColor='white';">






<p id="slowLoris">
Slow lorises are a group of several species of strepsirrhine primates which make up the genus Nycticebus.
<a href="javascript:void(0);" onClick="expandLoris();"><em>Click for more.</em></a>
</p>
An id is assigned to the paragraph, which will be used by the function. When the user
clicks the link, a function, expandLoris, is called.
This is the function.
function expandLoris() {
var expandedParagraph = "Slow lorises are a group of several species of trepsirrhine primates which
make up the genus Nycticebus. They have a round head, narrow snout, large eyes, and a variety of
distinctive coloration patterns that are species-dependent. The hands and feet of slow lorises have several
adaptations that give them a pincer-like grip and enable them to grasp branches for long periods of time.
Slow lorises have a toxic bite, a rare trait among mammals.";
document.getElementById("slowLoris").innerHTML = expandedParagraph;
}



I'm going to give the email field an id.

Next, I'm going to add an event-handler, using the keyword onSubmit.
<form onSubmit="checkAddress('email');">
Email:
<input type="text" id="email">
<input type="submit" value="Submit">
</form>
where the id that I added to the field comes in. Here's the code for the function.
1 function checkAddress(fieldId) {
2 if (document.getElementById(fieldId).value === "") {
3 alert("Email address required.");
4 }
5 }

<form>
ZIP:<br>
<input type="text" id="zip" onBlur="fillCity();"><br>
City:<br>
<input type="text" id="city">
</form>
When the user clicks out of the ZIP field, the onBlur event triggers the fillCity
function. This is the code.
1 function fillCity() {
2 var cityName;
3 var zipEntered = document.getElementById("zip").value;
4 switch (zipEntered) {
5 case "60608" :
6 cityName = "Chicago";
7 break;
8 case "68114" :
9 cityName = "Omaha";
10 break;
11 case "53212" :
12 cityName = "Milwaukee";
13 }
14 document.getElementById("city").value = cityName;
15 }
This example shows that you can not only read a value in a field with
document.getElementById..., but can also "write" a value into a field.

<img src="blobfish.jpg" id="ugly" onClick="makeInvisible();">
You have a CSS class for invisibility.
.hidden {display:none;}
The function called by the event handler gives the image a class of "hidden," so it
disappears.
1 function makeInvisible() {
2 document.getElementById("ugly").className = "hidden";
3 }
When the function is called, it assigns the "hidden" class to the element with the id "ugly."
The image disappears.
This is just a variation on things you've already learned,
document.getElementById(theElementId).value (for form fields) and
document.getElementById(theElementId).innerHTML (for paragraphs, divs, and
other HTML elements).
It's className, in camelCase, not class.
Assigning a class to an element this way replaces any classes that the element has been
assigned in the static markup.


If you want to add a class to an element, preserving its existing classes, you can do it. For
example, suppose you have a paragraph with a class that styles it in Verdana, size 1 em. When
the user mouses over it, you want to double its size to 2 em. But you don't want to lose the
Verdana styling of its original class. Rather than replace the class that styles it in Verdana, you
want to retain that class and add the class that enlarges the font. Let's say the element has the id
164
"p1". This is the function.
1 function makeBig() {
2 document.getElementById("p1").className += " big";
3 }
Compared with the code that replaces all the existing classes with a new one, this code
has two small differences.
It's += instead of just =.
A space before the class name is required


var par = document.getElementsByTagName("p");The variable, par, now holds an array-like collection of all the paragraphs in the
document. Suppose, to keep things simple, that the body of the document comprises just three
paragraphs.
<p>This bed is too small.</p>
<p>This bed is too big.</p>
<p>This bed is just right.</p>
par[0] is the first paragraph. par[1] is the second paragraph. par[2] is the third
paragraph. par.length is 3, the number of items in the collection.
If you write...
var textInMiddleParagraph = par[1].innerHTML;


<p id="demo"></p>

<script>
var fruits, text, fLen, i;
fruits = ["Banana", "Orange", "Apple", "Mango"];
fLen = fruits.length;

text = "<ul>";
for (i = 0; i < fLen; i++) {
  text += "<li>" + fruits[i] + "</li>";
}
text += "</ul>";

document.getElementById("demo").innerHTML = text;
</script>

The instanceof operator returns true when used on an array:document.getElementById("demo").innerHTML = fruits instanceof Array;
The join() method also joins all array elements into a string.

It behaves just like toString(), but in addition you can specify the separator:document.getElementById("demo").innerHTML = fruits.join(" * ");

 Math.max.apply(null, arr); for using sort need comparator function in case of numbers sort(function(a,b)r{return a-b;};));
The forEach() method calls a function (a callback function) once for each array element.
var numbers = [45, 4, 9, 16, 25];
numbers.forEach(myFunction);

function myFunction(value) {
  txt = txt + value + "<br>";


The map() method creates a new array by performing a function on each array element.

The map() method does not execute the function for array elements without values.

The map() method does not change the original array.

var numbers1 = [45, 4, 9, 16, 25];
var numbers2 = numbers1.map(myFunction);

document.getElementById("demo").innerHTML = numbers2;

function myFunction(value, index, array) {
  return value * 2;
}


The filter() method creates a new array with array elements that passes a test.

The test() method tests for a match in a string.

This method returns true if it finds a match, otherwise it returns false.
var str = "The best things in life are free";
var patt = new RegExp("e");
var res = patt.test(str);
var over18 = numbers.filter(myFunction);

function myFunction(value, index, array) {
  return value > 18;

The reduce() method runs a function on each array element to produce (reduce it to) a single value.

var numbers1 = [45, 4, 9, 16, 25];
var sum = numbers1.reduce(myFunction);

function myFunction(total, value, index, array) {
  return total + value;
}
The every() method check if all array values pass a test.
var numbers = [45, 4, 9, 16, 25];
var allOver18 = numbers.every(myFunction);

document.getElementById("demo").innerHTML = "All over 18 is " + allOver18;

function myFunction(value, index, array) {
  return value > 18;
}All over 18 is false
The findIndex() method returns the index of the first array element that passes a test function.
var first = numbers.findIndex(myFunction);

function myFunction(value, index, array) {
  return value > 18;
}
forin for of for 
errors
<input id="demo" type="text">
<button type="button" onclick="myFunction()">Test Input</button>
<p id="p01"></p>

<script>
function myFunction() {
  var message, x;
  message = document.getElementById("p01");
  message.innerHTML = "";
  x = document.getElementById("demo").value;
  try {
    if(x == "") throw "empty";
    if(isNaN(x)) throw "not a number";
    x = Number(x);
    if(x < 5) throw "too low";
    if(x > 10) throw "too high";
  }
  catch(err) {
    message.innerHTML = "Input is " + err;
  } if (a>0)return("YES");
        else if(a==0) throw new Error("Zero Error");
        else  throw new Error("Negative Error");
}
</script>



Property	Description
validity	Contains boolean properties related to the validity of an input element.
validationMessage	Contains the message a browser will display when the validity is false.
willValidate	Indicates if an input element will be validated.

Property	Description
customError	Set to true, if a custom validity message is set.
patternMismatch	Set to true, if an element's value does not match its pattern attribute.
rangeOverflow	Set to true, if an element's value is greater than its max attribute.
rangeUnderflow	Set to true, if an element's value is less than its min attribute.
stepMismatch	Set to true, if an element's value is invalid per its step attribute.
tooLong	Set to true, if an element's value exceeds its maxLength attribute.
typeMismatch	Set to true, if an element's value is invalid per its type attribute.
valueMissing	Set to true, if an element (with a required attribute) has no value.
valid	Set to true, if an element's value is valid.

<input id="id1" type="number" max="100">
<button onclick="myFunction()">OK</button>

<p id="demo"></p>

<script>
function myFunction() {
  var txt = "";
  if (document.getElementById("id1").validity.rangeOverflow) {
    txt = "Value too large";
  }
  document.getElementById("demo").innerHTML = txt;
}
</script>
Any JavaScript object can be stringified (converted to a string) with the JavaScript function JSON.stringify():
var myString = JSON.stringify(person);
JSON.stringify will not stringify functions:<script>
var person = {name:"John", age:function () {return 30;}};
person.age = person.age.toString();

var myString = JSON.stringify(person);
document.getElementById("demo").innerHTML = myString;
</script>
 var str = "Is this all there is?";
  var patt1 = /[^a-h]/g;
  var result = str.match(patt1);
function vowelsAndConsonants(s) {
    var pattern=/[a,e,i,o,u]/g;
    var result=s.match(pattern);
    /*for(var i=0;i<result.length;i++){
        console.log(result[i]);
    }*/
    var pattern1=/[^a,e,i,o,u]/g;
    var result1=s.match(pattern1);
    var r= result.concat(result1);
for(var i=0;i<r.length;i++){
        console.log(r[i]);
    }
}
 // "cdbbdbsbz".match(/d(b+)d/g) outputs Array [ "dbbd" ]



var patt1 = /^is/m;Do a multiline search for "is" at the beginning of each line in a string:
Do a global, multiline search for "is" at the end of each line in a string:var patt1 = /is$/gm;
The n+ quantifier matches any string that contains at least one n.
var patt1 = /n+/g;
Do a global search for at least one word character:var patt1 = /\w+/g;
The n* quantifier matches any string that contains zero or more occurrences of n.
Do a global search for an "l", followed by zero or more "o" characters:var patt1 = /lo*/g;
Do a global search for a "1", followed by zero or** one **"0" characters:

var str = "1, 100 or 1000?";
var patt1 = /10?/g;
Do a global search for a substring that contains a sequence of at least three digits:

var str = "100, 1000 or 10000?";
var patt1 = /\d{3,}/g;
<script>
function myFunction() {
  var str = "That's hoot!";
  var patt1 = /h..t/g;
  var result = str.match(patt1);
  document.getElementById("demo").innerHTML = result;
}
</script>
hoot

The includes() method determines whether a string contains the characters of a specified string.

This method returns true if the string contains the characters, and false if not.

Note: The includes() method is case sensitive.
var str = "Hello world, welcome to the universe.";
var n = str.includes("world");Use the prototype property to add a new property to all objects of a given type:<script>
function employee(name, jobtitle, born) {
  this.name = name;
  this.jobtitle = jobtitle;
  this.born = born;
}
employee.prototype.salary = 2000;

var fred = new employee("Fred Flintstone", "Caveman", 1970);
document.getElementById("demo").innerHTML = fred.salary;
</script>
Make a new string by copying a string twice:

var str = "Hello world!";
str.repeat(2);The JavaScript prototype property also allows you to add new methods to objects constructors:

Example
function Person(first, last, age, eyecolor) {
  this.firstName = first;
  this.lastName = last;
  this.age = age;
  this.eyeColor = eyecolor;
}

Person.prototype.name = function() {
  return this.firstName + " " + this.lastName;
};

With the apply() method, you can write a method that can be used on different objects.var person = {
  fullName: function() {
    return this.firstName + " " + this.lastName;
  }
}
var person1 = {
  firstName: "Mary",
  lastName: "Doe"
}
person.fullName.apply(person1);  // Will return "Mary Doe"
self invoking function define once and use......variable.....
var add = (function (name) {
  var counter = 0;
  return function () {counter += 1; return (counter.toString()+name);}
})();
undefined
add("sai");
"1sai"
add("sai");
"2sai"
add("sai");
"3sai"
add("sai");
"4sai"





Method	Description
document.getElementById(id)	Find an element by element id
document.getElementsByTagName(name)	Find elements by tag name
document.getElementsByClassName(name)	Find elements by class name
Changing HTML Elements
Property	Description
element.innerHTML =  new html content	Change the inner HTML of an element
element.attribute = new value	Change the attribute value of an HTML element
element.style.property = new style	Change the style of an HTML element
Method	Description
element.setAttribute(attribute, value)	Change the attribute value of an HTML element
Adding and Deleting Elements
Method	Description
document.createElement(element)	Create an HTML element
document.removeChild(element)	Remove an HTML element
document.appendChild(element)	Add an HTML element
document.replaceChild(new, old)	Replace an HTML element
document.write(text)	Write into the HTML output stream

Adding Events Handlers
Method	Description
document.getElementById(id).onclick = function(){code}	Adding event handler code to an onclick event
Finding HTML Objects
The first HTML DOM Level 1 (1998), defined 11 HTML objects, object collections, and properties. These are still valid in HTML5.

Later, in HTML DOM Level 3, more objects, collections, and properties were added.

Property	Description	DOM
document.anchors	Returns all <a> elements that have a name attribute	1
document.applets	Returns all <applet> elements (Deprecated in HTML5)	1
document.baseURI	Returns the absolute base URI of the document	3
document.body	Returns the <body> element	1
document.cookie	Returns the document's cookie	1
document.doctype	Returns the document's doctype	3
document.documentElement	Returns the <html> element	3
document.documentMode	Returns the mode used by the browser	3
document.documentURI	Returns the URI of the document	3
document.domain	Returns the domain name of the document server	1
document.domConfig	Obsolete. Returns the DOM configuration	3
document.embeds	Returns all <embed> elements	3
document.forms	Returns all <form> elements	1
document.head	Returns the <head> element	3
document.images	Returns all <img> elements	1
document.implementation	Returns the DOM implementation	3
document.inputEncoding	Returns the document's encoding (character set)	3
document.lastModified	Returns the date and time the document was updated	3
document.links	Returns all <area> and <a> elements that have a href attribute	1
document.readyState	Returns the (loading) status of the document	3
document.referrer	Returns the URI of the referrer (the linking document)	1
document.scripts	Returns all <script> elements	3
document.strictErrorChecking	Returns if error checking is enforced	3
document.title	Returns the <title> element	1
document.URL	Returns the complete URL of the document	1

This example finds the element with id="main", and then finds all <p> elements inside "main":
var x = document.getElementById("main");
var y = x.getElementsByTagName("p");
Finding HTML Elements
Often, with JavaScript, you want to manipulate HTML elements.

To do so, you have to find the elements first. There are several ways to do this:

Finding HTML elements by id
Finding HTML elements by tag name
Finding HTML elements by class name
Finding HTML elements by CSS selectors
Finding HTML elements by HTML object collections
This example finds the form element with id="frm1", in the forms collection, and displays all element values:var text = "";
var i;var x = document.forms["frm1"];
for (i = 0; i < x.length; i++) {
  text += x.elements[i].value + "<br>";
}
document.getElementById("demo").innerHTML = text;

<img id="myImage" src="smiley.gif">

<script>
document.getElementById("myImage").src = "landscape.jpg";
<p id="p2">Hello World!</p>

<script>
document.getElementById("p2").style.color = "blue";
</script>
function onlyUnique(value, index, self) { 
    return self.indexOf(value) === index;
}

// usage example:
var a = ['a', 1, 'a', 2, '1'];
var unique = a.filter( onlyUnique ); // returns ['a', 1, 2, '1']
var r=ab.filter((a,b)=>ab.indexOf(a)===b );
r;

animation
<!DOCTYPE html>
<html>
<style>
#container {
  width: 400px;
  height: 400px;
  position: relative;
  background: yellow;
}
#animate {
  width: 50px;
  height: 50px;
  position: absolute;
  background-color: red;
}
</style>
<body>

<p><button onclick="myMove()">Click Me</button></p> 

<div id ="container">
  <div id ="animate"></div>
</div>

<script>
function myMove() {
  var elem = document.getElementById("animate");   
  var pos = 0;
  var id = setInterval(frame, 4);
  function frame() {
    if (pos == 350) {
      clearInterval(id);
    } else {
      pos+=10; 
      elem.style.top = pos + "px"; 
      elem.style.left = pos + "px"; 
    }
  }
}
</script>

</body>
</html>
               dom event
The onload and onunload events are triggered when the user enters or leaves the page.
The onchange event is often used in combination with validation of input fields.

Below is an example of how to use the onchange. The upperCase() function will be called when a user changes the content of an input field.
<!DOCTYPE html>
<html>
<head>
<script>
function myFunction() {
  var x = document.getElementById("fname");
  x.value = x.value.toUpperCase();
}
</script>
Enter your name: <input type="text" id="fname" onchange="myFunction()">

<p>When you leave the input field, a function is triggered which transforms the input text to upper case.</p>

</body>
</html>

</head>
<body>

The addEventListener() method attaches an event handler to the specified element.

The addEventListener() method attaches an event handler to an element without overwriting existing event handlers.

You can add many event handlers to one element.

You can add many event handlers of the same type to one element, i.e two "click" events.

You can add event listeners to any DOM object not only HTML elements. i.e the window object.

The addEventListener() method makes it easier to control how the event reacts to bubbling.

When using the addEventListener() method, the JavaScript is separated from the HTML markup, for better readability and allows you to add event listeners even when you do not control the HTML markup.

You can easily remove an event listener by using the removeEventListener() method.

Syntax
element.addEventListener(event, function, useCapture);
The first parameter is the type of the event (like "click" or "mousedown" or any other HTML DOM Event.)

The second parameter is the function we want to call when the event occurs.

The third parameter is a boolean value specifying whether to use event bubbling or event capturing. This parameter is optional.The addEventListener() method allows you to add many events to the same element, without overwriting existing events:

Example
element.addEventListener("click", myFunction);
element.addEventListener("click", mySecondFunction);
  

<script>
window.addEventListener("resize", function(){
  document.getElementById("demo").innerHTML = Math.random();
});
</script>
DOM Nodes
According to the W3C HTML DOM standard, everything in an HTML document is a node:

The entire document is a document node
Every HTML element is an element node
The text inside HTML elements are text nodes
Every HTML attribute is an attribute node (deprecated)
All comments are comment nodes
DOM HTML tree
With the HTML DOM, all nodes in the node tree can be accessed by JavaScript.

New nodes can be created, and all nodes can be modified or deleted.

Node Relationships
The nodes in the node tree have a hierarchical relationship to each other.

The terms parent, child, and sibling are used to describe the relationships.

In a node tree, the top node is called the root (or root node)
Every node has exactly one parent, except the root (which has no parent)
A node can have a number of children
Siblings (brothers or sisters) are nodes with the same parent
<html>

  <head>
    <title>DOM Tutorial</title>
  </head>

  <body>
    <h1>DOM Lesson one</h1>
    <p>Hello world!</p>
  </body>

</html>
Node tree
From the HTML above you can read:

<html> is the root node
<html> has no parents
<html> is the parent of <head> and <body>
<head> is the first child of <html>
<body> is the last child of <html>
and:

<head> has one child: <title>
<title> has one child (a text node): "DOM Tutorial"
<body> has two children: <h1> and <p>
<h1> has one child: "DOM Lesson one"
<p> has one child: "Hello world!"
<h1> and <p> are siblings
Navigating Between Nodes
You can use the following node properties to navigate between nodes with JavaScript:

parentNode
childNodes[nodenumber]
firstChild
lastChild
nextSibling
previousSibling
<html>
<body>

<h1 id="id01">My First Page</h1>
<p id="id02">Hello!</p>

<script>
document.getElementById("id02").innerHTML = document.getElementById("id01").childNodes[0].nodeValue;
</script>
To add a new element to the HTML DOM, you must create the element (element node) first, and then append it to an existing element.
</body>
</html>

<div id="div1">
  <p id="p1">This is a paragraph.</p>
  <p id="p2">This is another paragraph.</p>
</div>

<script>
var para = document.createElement("p");
var node = document.createTextNode("This is new.");
para.appendChild(node);

var element = document.getElementById("div1");
element.appendChild(para);
</script>

Removing Existing HTML Elements
To remove an HTML element, use the remove() method:

Example
<div>
  <p id="p1">This is a paragraph.</p>
  <p id="p2">This is another paragraph.</p>
</div>

<script>
var elmnt = document.getElementById("p1");
elmnt.remove();
</script>
To replace an element to the HTML DOM, use the replaceChild() method:

Example
<div id="div1">
  <p id="p1">This is a paragraph.</p>
  <p id="p2">This is another paragraph.</p>
</div>

<script>
var para = document.createElement("p");
var node = document.createTextNode("This is new.");
para.appendChild(node);

var parent = document.getElementById("div1");
var child = document.getElementById("p1");
parent.replaceChild(para, child);
</script>

<p><strong>Note:</strong> Whitespace inside elements is considered as text, and text 
is considered as nodes. In this example, index 0, 2 and 4 in DIV are text nodes.</p>     
                                adding animation using js



<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
.mat{
  background-color:bisque;
  animation-name: hello;
  animation: hello 2s ease 0s 5 alternate ;
}
@keyframes hello{
  0%{
    background-color:blue;
  }
  50%{
    background-color: aqua;
  }
  100%{
    background-color: bisque;
  }
}



  </style>
</head>
<body>
  <a href="#" onclick="myfunction()" id="myanchor">click me</a>
  <h1 id="H1"> hello hi</h1>
  
</body>
<script>
  function myfunction(){
    var x=document.getElementById("H1");
    x.className+=" mat";
  }
</script>
</html>
var re=(/^(Mr\.|Mrs\.|Dr\.|Er\.|Ms\.)\s?[a-z|A-Z]+$/)should start so^ and contain'Mr.', 'Mrs.', 'Ms.', 'Dr.', or 'Er.',zero or one whitespace so \s? amd end with letters one or more so +$
***
