Here's an example code: <br />
```
function draw() {
  background("lightblue");
  /*Put your main animations and code here*/
	
	penColor("blue");  
  t.rect(turt.x, turt.y, 200, 200);
	
  showFrames();
}


/*Run Code*/
animations();
```
<br />
You have to put everything you want to animate (or draw) in the draw function. <br />
There's documentation of all functions in the drawing wiki page. <br />
Then you need the showFrames(); function inside of the draw function. <br />
Yes you can use functions inside the draw loop as well. <br />
uhh what else.. <br />
<br />
Use the animations(); function outside of it to make everything go.