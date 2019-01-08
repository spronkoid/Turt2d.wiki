# Initializing a Project
The library works on top of P5JS as a turtle; a concept well known in basic programming. It is a way to draw basic shapes and lines, using minimal code. But.. We need to create the turtle itself first.
<br />
An easy way to do this in Turt2D (lmao it sounds like turd) would be:
-------------------------
<br />
```javascript
function init() {
  frameRate = 30; /* To make a set frame rate */
  initFrames(); /* To push the frame rate to the project */
}

```
<br />
As the code says, you have to have an init() function in the start of your code. This is just for uhh.. purposes.
<br />
You also need to set the frame rate using the frameRate variable. You can set it to be any number you'd like. It is recommended to have 30 frames per second to have a smooth, undemanding, frame rate; that doesn't slow your computer down.
<br />
You need the initFrames(); function aswell to push the frame rate to the rest of the project, so you can dynamically change the frame rate mid-animation, and can be used for slow motion, or high-level projects.