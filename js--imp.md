filter,map,arrow,find,rest,spread,promise,async,pipe,routing,lazy loading,es6 features,immutability,project,

es6--1,let,var let is block scope,var is function scope hoisted at top
2.template literals - use "hdhdhd ${name} hhhffh" insted of"hdhd"+"name+"jhdhdhdh";
3 for-of loop to iterate over items in arry
4Now, in ES6 you can specify default values to the function parameters. This means that if no arguments are provided to function when it is called these default parameters values will be used. This is one of the most awaited features in JavaScript. Here's an example:

ExampleTry this code »
function sayHello(name='World') {
    return `Hello ${name}!`;
}

console.log(sayHello()); // Hello World!
console.log(sayHello('John')); // Hello John!
5.Arrow Functions-As you can see thre is no function and return keyword in arrow function declaration.
// Function Expression
var sum = function(a, b) {
    return a + b;
}
console.log(sum(2, 3)); // 5

// Arrow function
var sum = (a, b) => a + b;
console.log(sum(2, 3)); // 5

A rest parameter is specified by prefixing a named parameter with rest operator (...) i.e.
 three dots. Rest parameter can only be the last one in the list of parameters, and there 
can only be one rest parameter. Take a look at the following example, to see how it works:
function sortNames(...names) {
    return names.sort();
}

alert(sortNames("Sarah", "Harry", "Peter")); // Harry,Peter,Sarah
alert(sortNames("Tony", "Ben", "Rick", "Jos")); // John,Jos,Rick,Tony
function sumAll(...args) { // args is the name for the array
  let sum = 0;

  for (let arg of args) sum += arg;

  return sum;
}

alert( sumAll(1) ); // 1
alert( sumAll(1, 2) ); // 3
alert( sumAll(1, 2, 3) ); 
6.The spread operator, which is also denoted by (...), performs the exact opposite function of the rest operator. The spread operator spreads out (i.e. splits up) an array and passes the values into the specified function, as shown in the following example:

ExampleTry this code »
function addNumbers(a, b, c) {
    return a + b + c;
}

let numbers = [5, 12, 8];

// ES5 way of passing array as an argument of a function
alert(addNumbers.apply(null, numbers)); // 25

// ES6 spread operator
alert(addNumbers(...numbers)); // 25
The spread operator can also be used to insert the elements of an array into another array without using the array methods like push(), unshift() concat(), etc.

ExampleTry this code »
let pets = ["Cat", "Dog", "Parrot"];
let bugs = ["Ant", "Bee"];

// Creating an array by inserting elements from other arrays
let animals = [...pets, "Tiger", "Wolf", "Zebra", ...bugs];

alert(animals); // Cat,Dog,Parrot,Tiger,Wolf,Zebra,Ant,Bee

var items=[{
  name:'bike',price:2000},
  {name:'albumn',price:3000},
  {name:'albumnh',price:300}
];
const found=items.filter((item)=>{
 // if(item.name=='albumn')
  return item.price>=2000;
});const found1=items.find((item)=>{
 // if(item.name=='albumn')
  return item.price==2000;
});
const found2=items.map((item)=>{
  if(item.price>=400){
    return item.price;
  }})
const found3=items.map((item)=>{
  
    return item.price;})
const found4=items.reduce((total,item)=>{
    return total+item.price;
  },0)

console.log(found);
console.log(found1);
console.log(found2);
console.log(found3);
console.log(found4);
var arr1=[1,2,3,4,5,6];
const found5=arr1.includes(2);

  console.log(found5);
