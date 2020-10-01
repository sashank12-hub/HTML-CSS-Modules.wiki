USE WAYPOINT JQUERY TO ASSIGN CHANGES WHILE SCROLLING
<!doctype html>
<html>
<head>
    <title>jQuery Course</title>
    <style>
        li {
            color:blue;
        }
    </style>
</head>
<body>
  <div id="output">Output2 Content</div>
    <div class="one">Some content</div>
        <div class="one">Some content 1</div>
        <div class="one">Some content 2</div>
        <div class="one">Some content 3</div>
        <div class="one">Some content 4</div>
        <div class="one">Some content 5</div>
    
    <ul><li>One</li><li>Two</li><li>Three</li><li>Four</li></ul>
    
    <input type="text" value="helloworld" id="myInput" >
<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.2/jquery.min.js"></script>
<script>
    $(document).ready(function(){
        
        $("li").each(function(i,e){
            console.log(e);
            console.log(i);
            $(e).text((i+1)+" Count");
        })
        
        $("#output").prepend("PREPEND");
        $("#output").append("APPEND");
        $("#output").before("BEFORE ");
        $("#output").after("AFTER");
        
        $("#output").empty();
        $("#output").remove();
        
        
        
       
        $(".one").html("inner<BR>HTML");
        $(".one").text("inner<BR>HTML");
        $("#myInput").val("New Content");
      
        var myHolder = $("#myInput").val();
        $(".one").html(myHolder);
          
    })
    </script>
</body>
</html>

Fullscreen
<!doctype html>
<html>

<head>
    <title>jQuery Course</title>
    <style>
        li:nth-child(3) {
            color: blue;
        }
    </style>
</head>

<body>
    <div id="output">Output2 Content</div>
    <div class="one"><a href="#" id="myClicker">Click me</a> Some content</div>
    <p id="grandparent">
        <div class="parentone">
            <div class="childone">
                <p class="one">Child #1</p>
            </div>
            <div class="childtwo">
                <p class="two">Child #2</p>
            </div>
            <div class="childthree">
                <p class="one">Child #3</p>
            </div>
            <p>I'm a paragraph</p>
        </div>
    </p>
    <input type="text" value="helloworld" id="myInput">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.2/jquery.min.js"></script>
    <script>
        $(document).ready(function () {
            console.log($(".two").parent());
            console.log($(".two").parents());

            console.log($(".parentone").children());
            /*
            $(".parentone").children().each(function(index){
                $(this).text(index+ " new one");
            })
            */
            //$(".parentone").children("div.childtwo").html("CHILD ONE");
            //$(".parentone").find("div p").html("PARAGRAPH");
            //$(".parentone div.childone").siblings("div").html("NEW P content");
            //$(".childone").next().html("NEXT");
            //$(".childone").nextAll().html("nextall");
            //$(".parentone").children().first().html("FIRST CHILD");
            //$(".parentone").children().last().html("LASTCHILD");
            //$(".parentone").children().eq(1).html("SECOND");
            $(".one").filter("p").html("FILTERED");
            
            
            
            
        })
    </script>
</body>

</html>

<!doctype html>
<html>

<head>
    <title>jQuery Course</title>
    <style>
        li:nth-child(3) {
            color: blue;
        }
        
        #grandparent {}
        
        .myClassa {
            background-color: beige;
            color: cornflowerblue;
        }
        
        .myClassb {
            background-color: black;
            color: white;
        }
    </style>
</head>

<body>
    <div id="output">Output2 Content</div>
    <div class="one"><a href="#" id="myClicker">Click me</a> Some content</div>
    <img id="myimage" src="http://lorempixel.com/200/200" />
    <div id="grandparent">
        <div class="parentone">
            <div class="childone">
                <p class="one myClassb">Child #1</p>
            </div>
            <div class="childtwo">
                <p class="two myClassb">Child #2</p>
            </div>
            <div class="childthree">
                <p class="one myClassb">Child #3</p>
            </div>
            <p>I'm a paragraph</p>
        </div>
    </div>
    <input type="text" value="helloworld" id="myInput">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.2/jquery.min.js"></script>
    <script>
        $(document).ready(function () {
            $("#myimage").css("position", "absolute");
            $("#myimage").css("top", "200px");

            $(".childone").click(function () {
                $("#myimage").animate({
                    opacity: 0.5,
                    left: "+=20px"
                }, 1000, myFunction)
            })

            function myFunction() {
                $("#output").html("WORKING");
            }

            $(".childone").click(function () {
                $("#myimage").fadeOut(500);
            })
            $(".childtwo").click(function () {
                $("#myimage").fadeTo(200, 0.5);
            })
            $(".childthree").click(function () {
                $("#myimage").toggle(1000, myFunction)
            })

            $("#myimage").click(function () {
                $("#grandparent").slideToggle("slow", function () {
                    $("#output").html("SLIDE");
                })
            })

            function myFunction() {
                $("#output").html("WORKING");
            }

            $(".childone").click(function () {
                $("#myimage").hide(5000);
            })
            $(".childtwo").click(function () {
                $("#myimage").show(200);
            })
            $(".childthree").click(function () {
                $("#myimage").toggle(1000, myFunction)
            })

        })
    </script>
</body>

</html>

<!doctype html>
<html>

<head>
    <title>jQuery Course</title>
</head>

<body>
    <div id="output">Output1 Content</div>
    <div id="output2">Output2 Content</div>
    <div class="one"><a href="#" id="myClicker">Click me</a> Some content</div>
    <input type="text" value="hello world" id="myA">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.2/jquery.min.js"></script>
    <script>
        $(document).ready(function () {
            $("#myClicker").click(function (e) {
                e.preventDefault();
                var url = "https://api.myjson.com/bins/23xvb";
                var newdata = {
                    name: $("#myA").val()
                }

                $.post("ajax.php", newdata, function (d, status, xhr) {
                    console.log(status);
                    console.log(xhr);
                    $("#output").html(d);
                })

                $.ajax({
                    url: "ajax.php",
                    type: "POST",
                    data: newdata,
                    success: function (data, status, xhr) {
                        console.log(xhr);
                    },
                    error: function (data, status, xhr) {
                        console.log(xhr);
                    }
                })

                //$("#output").load("ajax.php");
                $.get("ajax.php", newdata, function (data) {
                    $("#output").html(data);
                })
                $.getJSON(url, function (data) {
                    console.log(data);
                    $("#output2").html(data.firstName);

                })

            })

        })
    </script>
</body>

</html>













<!doctype html>
<html>

<head>
    <title>jQuery Course</title>
    <style>
        div {
            margin: 20px;
        }
        
        .one {
            border: 1px solid black;
            display: inline-block;
            padding: 5px;
            background-color: azure;
        }
        
        .highlight {
            background-color: red;
        }
        
        #output {
            background-color: yellow;
            border: 2px solid black;
            padding: 10px;
        }
    </style>
</head>

<body>
    <div id="output">Output1 Content</div>

    <input id="pswa" class="matchField" type="text" />
    <br/>
    <input id="pswb" class="matchField" type="text" />
    <div id="status"></div>

    <div id="myForm">
        <input type="radio" value="Yes" name="myRadio">Yes
        <input type="radio" value="No" name="myRadio" checked>No
        <br>
        <input type="checkbox" value="send data" name="myCheck1" id="myCheck1"> Check Me
        <br>
        <input type="checkbox" value="send data 2" name="myCheck2" id="myCheck2" checked> Hide or Show Output Div
        <br> Select one
        <select>
            <option value="option1" selected="selected">Option 1</option>
            <option value="option2">Option 2</option>
            <option value="option3">Option 3</option>
            <option value="option4">Option 4</option>
        </select>
    </div>
    <div class="one"><a href="#" id="myClicker">Click me</a></div>
    <input type="text" value="TEST" id="myA" placeholder="name">

    <BR>
    <BR>

    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.2/jquery.min.js"></script>

    <script>
        $(document).ready(function () {
            $("#myCheck1").on("change", function () {
                console.log($(this));
                if ($(this).prop("checked")) {
                  var tel=prompt("hello");
                   // var sure = confirm("Are you sure?");
                    this.checked = tel;
                }
                $("#output").html("Checked");
            });

            $("#myCheck2").change(function () {
                if (this.checked) {
                    $("#output").show();
                } else {
                    $("#output").hide();
                }
            });

            $("#myForm input:radio").change(function () {
                var result = "RADIO CHANGED TO : " + $(this).val();
                myAjax(result);
                $("#status").html(result);
            })

            $("#myClicker").click(function (e) {
                e.preventDefault();
                myAjax($("#myA").val());
            });

            function myAjax(a) {
                var newdata = {
                    name: a
                }
                $.ajax({
                    url: "ajax.php",
                    type: "POST",
                    data: newdata,
                    success: function (data, status, xhr) {
                        console.log(xhr.responseText);
                        $("#output").html(xhr.responseText);
                    },
                    error: function (data, status, xhr) {
                        console.log(xhr);
                    }
                });

            }

            $("#myForm select").change(function () {
                myAjax($(this).val());
            });
        });
    </script>
</body>

</html>
