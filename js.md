console.log-normal display
alert-popup
prompt-to get input from popup
var can be anydatatype
operators: +,-,*,/,>,<,type of,



java script
.call..apply
typeof
numbers,strings,boolean,null,nan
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
numbers.reverse;---both for numbers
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



