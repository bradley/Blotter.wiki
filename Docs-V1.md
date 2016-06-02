# Overview
### GLSL Backed Text Effects with Ease
When applying effects to text on the web, designers have traditionally been constrained to those provided by CSS. In the majority of cases this is entirely suitable – text is text right? Yet still, there exist numerous examples of designers combining CSS properties or gifs and images to create effects that evoke something more playful. In recent years WebGl, eased through tools like Three.js, and the more foreboding GLSL for graphics programming have grown in popularity and do, together, provide a potential for effects that transcend the constraints of CSS and other workarounds. Unfortunately, WebGl and GLSL are often too complicated or require too much time to learn in order to be viable for the majority of use cases where an individual wants to be experiment with text effects. Blotter strives to solve this by providing a simplified interface for building text effects that utilize GLSL shaders without requiring that the designer know GLSL. Blotter has a growing library of configurable effects while also providing ways for student or experienced GLSL programmers to quickly bootstrap new ones.

### Atlasing Effects in a Single WebGl Back Buffer
Browsers limit the number of live WebGl contexts in the document. Because Blotter effects are backed by GLSL shaders, normally this would mean the developer would face a limit on the number of DOM elements that Blotter effects could be applied to. To solve this, Blotter uses an atlas to map elements that share the same effects so that they may be rendered together in a single WebGl context. The resulting image data of this back buffer is then output to individual 2D contexts for each element.

### Animation Loop
Blotter's rendering runs on an internal animation loop. Rather than executing on a time based interval, the animation loop uses `requestAnimationFrame` to match the brower's display refresh rate and pause when the user navigates to other browser tabs; improving performance and preserving the battery life on the user's device.

# Getting Started

Before you can use Three.js, you need somewhere to display it. Save the following HTML to a file on your computer, along with a copy of three.js in the js/ directory, and open it in your browser.

In order to start any of these demos you'll want to download two.js and add it to your <html> document. Once downloaded add this tag to the <head> of your document: <script src="./path-to-two/two.js"></script>. When you visit the page, you should be able to open up the console and type Two. If this returns a function then you're ready to begin!



To get started with Blotter, you'll want to download `blotter.js` and include it in the `head` of your `html` document. 