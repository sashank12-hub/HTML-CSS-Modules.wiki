transform: rotate(20deg);
transform: scale(2,3);div {
  transform: skew(20deg);
}
 transform:translate(x,y)



div {
  width: 100px;
  height: 100px;
  background: red;
  transition: width 2s, height 4s;
}

div:hover {
  width: 300px;
  height: 300px;
}
</style>
</head>
<body>

<h1>The transition Property</h1>

<p>Hover over the div element below, to see the transition effect:</p>

<div></div>
div {
  width: 100px;
  height: 100px;
  background: red;
  transition: width 2s, height 4s;
}

div:hover {
  width: 300px;
  height: 300px;
}transition-timing-function: linear;
div {
  width: 100px;
  height: 100px;
  background: red;
  transition: width 2s, height 2s, transform 2s;
}

div:hover {
  width: 300px;
  height: 300px;
  transform: rotate(180deg);
}
specify all properties in: hover{}
and term transition in normal div with its props like transition-delay
transition-duration
transition-property
transition-timing-function


animations

@keyframes
animation-name
animation-duration
animation-delay
animation-iteration-count
animation-direction
animation-timing-function
animation-fill-mode
animation



div {
  width: 150px;
  height: 100px;
  background-color: red;
  position: relative;
  animation-name: example;
  animation-duration: 4s;
  animation-delay: 2s;
  animation-iteration-count: infinite;
}

@keyframes example {
  0%   {background-color:red;  transform:rotateX(0deg);}
 
  50%  {background-color:blue;transform:rotateX(180deg);}
  
  100% {background-color:red;transform:rotateX(360deg); }
}

