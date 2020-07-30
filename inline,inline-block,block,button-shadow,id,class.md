inline :takes req space
inline -block: can increase width n height
block -entire width

Block elements start in a new line and take the entire width of the screen. These elements have a default display value of block.For example,<h1>, <p>, <ul>, <ol>, <div> and many more.Inline element don't start on a new line and only take the width required to wrap the content. These are the elements which have default display value as inline.For example,<img />, <span>, <b>, <i>, <a>, <button> and many more.Full Reference: https://www.w3schools.com/html/html_blocks.asp

Adding BordersBorder Style: border-style (dotted, dashed, solid, double, none, mixed)Border Width: border-widthBorder Color: border-colorShorthand Property:border: 1px solid blue;Rounded Corners: Border-Radius
Styling ButtonsWe can use the general CSS properties like font-size, color, background-color, border etc to add styles to buttons.We can also use the hover pseudo-class to add hover effects.We can change the cursor to pointer.Cursor: pointer, not-allowed, progress, grab, zoom-in, zoom-out.Cursor Full Reference: https://www.w3schools.com/cssref/pr_class_cursor.asp
Adding ShadowsWe can add shadows to:-Text : text-shadow-Box : box-shadowSyntax:text-shadow/box-shadow: right-offset bottom-offset spread color;For example,text-shadow/box-shadow: 4px 4px 8px #cccccc;
To add links we can use the <a> tag.Syntax:<a href=”target-url”>label</a>For example,<a href=”https://www.google.com”>Google</a>Note:It accepts an attribute called target=”_blank” to open the link in a new window.
The “id” attributeHTML provides us with an attribute called “id” for uniquely identifying the elements.The “id” attribute can be used to bookmark sections and add styles to the HTML element.No two HTML elements in a web page should have the same “id”.Syntax:<elem id=”id-name”></elem>For example:<imgid=”logo” src=”https://im.gur/97djmd.png” alt=”Logo” />