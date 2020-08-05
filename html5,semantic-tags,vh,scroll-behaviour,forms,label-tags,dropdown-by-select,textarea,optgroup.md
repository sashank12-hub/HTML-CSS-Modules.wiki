HTML5: The New Features●Semantic elements like <header>, <nav>, <main>, <section> etc.●Added inbuilt support for audio and video files.●Added inbuilt support for vector graphics like SVG and Canvas.●Multiple storage options like Application Cache, SQL Database and Web Storage.●JS Web Worker API which allows JS and browser interface to run on different threads.

Structural elements are used to structure content - these tags tell the browser how to display the content on the page. They give no indication as to what type of content they contain.For example, <div>, <span> etc.Semantic tags address this shortcoming by indicating clearly what role is played by the content in those tags. That explicit information helps search engines like Google and Bing to better understand which content is important, which is subsidiary, which is for navigation.For example, <header>, <main>, <article> etc.
<article><aside><details><figcaption><figure><footer><header><main><mark><nav><section><summary><time>
100vh-take entire height=viewportheight
scroll-behavior -to show scrolling can be auto,smooth,unset
label tag-to make selection even by selecting name
<html><header>
  <nav> <a class="q" href="#home">HOME</a>
    <a class="q" href="#about">ABOUT</a> <a class="q" href="#contact">CONTACT</a> </nav></header>
<main>
  
  <section id="home">
    home
    <form>
      <label >
      <input type="radio" name="gender"/> male
        </label>
      <label>
      <input type="radio" name="gender"/> female
        </label>
      <br>
       <label>
      <input type="checkbox" /> male
        </label>
      <label>
      <input type="checkbox" /> trans
        </label>
      <label>
      <input type="checkbox" name="gender"/> female
        </label>
      <p>name</p>
      <p>name</p>
      <input type ="text" name="full name"/>
      <p>email</p>
       <input type ="email" name="full name"/>
      <p>password</p>
       <input type ="password" name="full name"/>
      <input type="submit"/>
    </form>
  </section>
  <section id="about">
    about
  </section><section id="contact">
  contact
  </section>
  </html>











