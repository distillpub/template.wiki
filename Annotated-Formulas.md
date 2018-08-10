# Annotated Formulas

Mathematical formulas often describe complex circumstances succinctly and precisely. Unfortunately, the symbols used to describe objects in them need to be learned in order to read them fluidly.

A technique we have employed in past Distill posts is to spatially arrange formulas so we can explain terms in them inline. Unlike a paragraph containing explanations for each symbol, this keeps the expression and its explanation spatially close, hopefully making it easier to understand for readers new to the notation. Even for well-known notation this can help interpret terms in a new light.

## Examples

Here's a typical snippet from a paper:

<img src="images/styleguide/annotated-formulas/before.jpg" width="50%">

While this is not bad at all, observe how distributed explanations and symbols actually are:

<img src="images/styleguide/annotated-formulas/before-highlight.jpg" width="50%">

We work around this by laying out the formula with more space, allowing for inline explanations of individual terms:

<img src="images/styleguide/annotated-formulas/after.jpg" width="50%">

Compare how much closer explanations now are to the symbols they explain:

<img src="images/styleguide/annotated-formulas/before-after-highlight.jpg" width="75%">


## How-to

### Lay out statically in SVG

A simple option may be to simply lay out the formulas in a graphical SVG editor. We had good experiences with Adobe [Illustrator](https://www.adobe.com/products/illustrator.html) and Bohemian Coding's [Sketch](https://www.sketchapp.com/). Both offer free trials.

### Lay out statically in CSS with absolute positioning

A pure web-technologies solution is to use CSS absolute positioning for laying out  the formula. We have an [example of this technique here](https://github.com/distillpub/post--momentum/blob/master/public/index.html#L1027).

### Lay out dynamically in CSS Grid

CSS Grid is a new but already quite mature layout mode that allows a more traditional print-based grid model for CSS layout. We don't yet have a lot of experience using it for annotating formulas, but you can take a look at some [early attempts here](https://github.com/distillpub/post--simple-vae/blob/master/src/index.ejs#L126) to decide if these work better for you.

<video width="534" height="216" controls preload>
<source src="images/styleguide/annotated-formulas/css-grid-demo.mov" />
</video>

### Lay out directly in LaTeX

The LaTeX package `mathtools` provides the `\overbrace` and `\underbrace` macros. See an [example here](https://www.econgraphs.org/explanations/micro/public/externalities/tragedy_of_the_commons), and find the [official documentation in this PDF file](http://ftp.math.purdue.edu/mirrors/ctan.org/obsolete/info/math/voss/mathmode/Mathmode.pdf). Our LaTeX renderer, Katex, [supports these](https://github.com/Khan/KaTeX/releases/tag/v0.8.0) without specifying additional imports.

<img src="images/styleguide/annotated-formulas/latex-demo.png" width="75%">