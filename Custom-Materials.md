Blotter Materials describe how your texts will be rendered and provide the interface through which you can introduce variety in the characteristics of any effect. Blotter comes with a growing set of ready-to-use materials, but if you would like information on creating custom materials for private use, or for contributing new materials to Blotter, you should follow the guide below.

*Note: I'll do my best to explain concepts here in a understandable way, but this guide is for those interested in supplying their own GLSL code to create new effects in Blotter. If you're new to GLSL, you may find starting with [The Book of Shaders](https://thebookofshaders.com/) helpful, but dont be afraid to continue here. If you're experienced with GLSL, you may find this guide a little light, but feel free to [ask any questions](https://github.com/bradley/Blotter/issues?q=is%3Aopen+is%3Aissue+label%3Aquestion). 

# Custom Materials with Blotter.ShaderMaterial
Every Blotter material relies on its `mainImage` property for rendering its effect through a Fragment shader or, to put it more accurately, what is called a "Pixel Shader".

> What are pixel shaders?<br/>
> If you render a full screen quad, meaning that each of four points is placed in one of the four corners of the viewport, then the fragment shader for that quad is called pixel shader, because you could say that now each fragment corresponds to exactly one pixel of the screen. So a pixel shader is a fragment shader for a fullscreen quad.<br/>
> \- [https://stackoverflow.com/a/19452805](https://stackoverflow.com/a/19452805)