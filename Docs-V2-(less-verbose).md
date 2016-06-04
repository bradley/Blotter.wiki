# Overview
### GLSL Backed Text Effects with Ease
Blotter provides a simple interface for building and manipulating text effects that utilize GLSL shaders without requiring that the designer know GLSL. Blotter has a growing library of configurable effects while also providing ways for student or experienced GLSL programmers to quickly bootstrap new ones.

### Atlasing Effects in a Single WebGL Back Buffer
Blotter bypasses the limit browsers place on the number of live WebGL contexts in the document by using an atlas. This atlas maps elements that share the same effects so that they may be rendered together in a single WebGL context. The resulting image data is then output to individual 2d contexts for each element.

### Animation Loop
Rather than executing on a time based interval, Blotter's internal animation loop uses `requestAnimationFrame` to match the browser's display refresh rate and pause when the user navigates to other browser tabs; improving performance and preserving the battery life on the user's device.

### Event Based Callbacks
Blotter emits events to provide visibility into its lifecycle. Similarly, elements created for texts rendered through Blotter emit their own lifecycle events in addition to those regarding how users interact with these elements, such as a subset of the standard `MouseEvent` events. Any event may be hooked into and used for making updates to, for example, how your Blotter objects are being rendered.

### What Blotter Isn't
Any texts you pass to Blotter can be individually configured using familiar style properties. You can use custom font faces through the `@font-face` spec. However, Blotter ultimately renders the texts passed to it into 2d canvas elements. This means rendered text won't be selectable. Blotter is great for elements like titles, headings, and texts used for graphic purposes. It's not recommended that Blotter be used for bodies of text or think pieces.

# Getting Started

Before you can use Three.js, you need somewhere to display it. Save the following HTML to a file on your computer, along with a copy of three.js in the js/ directory, and open it in your browser.

In order to start any of these demos you'll want to download two.js and add it to your <html> document. Once downloaded add this tag to the <head> of your document: <script src="./path-to-two/two.js"></script>. When you visit the page, you should be able to open up the console and type Two. If this returns a function then you're ready to begin!



To get started with Blotter, you'll need to download `blotter.js` and include it in the `head` of your `html` document. 