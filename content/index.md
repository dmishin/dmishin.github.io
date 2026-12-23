---
title: Programming and Math
date: 2020-12-29
---

[TOC]

# Cellular automata
I really enjoy cellular automata since my childhood, when I first read about the Conway's Game of Life in a Scientific American article... 

I am especially interested in cellular automata in unusual spaces.

## [Minkowski plane cellular automata simulator](/minkovski-ca/index.html)
[![Minkowski plane cellular automata](/images/minkovski-ca.png)](/minkovski-ca/index.html)

A simulator of [cellular automata](https://en.wikipedia.org/wiki/Cellular_automaton) that live on the [Minkowski plane](https://en.wikipedia.org/wiki/Minkowski_plane) - a pseudo-metric space, where the distance between two points is given by Δx²−Δy².
In this space, hyperbolas play the role of circles, and every cell has an infinite number of neighbors. It is inspired by Greg Egan's novel *[Dichronauts](https://www.gregegan.net/DICHRONAUTS/DICHRONAUTS.html)*.

## [Hyperbolic cellular automata simulator](/hyperbolic-ca-simulator/index.html)
[![Random cells on a {7;3} tiling](/images/hyperbolic-cells.png)](/hyperbolic-ca-simulator/index.html)

A simulator of [cellular automata](https://en.wikipedia.org/wiki/Cellular_automaton), acting on a [regular tiling](https://en.wikipedia.org/wiki/Uniform_tilings_in_hyperbolic_plane) of the [hyperbolic plane](https://en.wikipedia.org/wiki/Hyperbolic_geometry).

It supports arbitrarily large configurations of cells, limited only by available memory. I learned a lot about finitely generated groups when writing it!

## Reversible CAs
### [Reversible Cellular Automata Simulator](/js-revca/index.html)
[![Interface](/images/simulator-interface.png?size=640:)](/images/simulator-interface.png)

An online (no installation needed) simulator of reversible cellular automata with Margolus neighborhood.
Blog posts:

* [Introduction to reversible cellular automata and simulator](http://dmishin.blogspot.com/2013/10/reversible-cellular-automata.html).
* [Single Rotation rule](http://dmishin.blogspot.com/2013/11/the-single-rotation-rule-remarkably.html): remarkably simple and rich rule. It is hard to believe that I am the first to discover it, but I did not see it described anywhere.
* [Alternating rules and knightships](http://dmishin.blogspot.com/2014/06/alternating-rules-and-knightships.html) - trickier rulesets that are supported by the simulator. 

### [Spaceships of the Single Rotation rule](/singlerot-spaceships/singlerot-spaceships.html)

Single Rotation is a simple reversible cellular automaton that operates on a field with Margolus neighborhood. Random initial conditions in this rule produce lots of different spaceships, some of them are in this catalog.
See [blog post](#) for details.

### [Single Rotation cellular automaton with smooth interpolation](/singlerot-smooth/singlerot-smooth.html)
[![](/singlerot-smooth/images/singlerot-smooth.png)](/singlerot-smooth/singlerot-smooth.html)
    
A simulator of the [Single Rotation](http://dmishin.blogspot.com/2013/11/the-single-rotation-rule-remarkably.html) cellular automaton that tracks positions of the cells and uses Lanczos interpolation to add intermediate frames. Its primary purpose is a nice visual effect, for experimenting with reversible cellular automata, see the [online simulator](http://dmishin.github.io/js-revca/index.html?rule=0,2,8,3,1,5,6,7,4,9,10,11,12,13,14,15&step=8&frame_delay=100&size=64x64&cell_size=6,1&phase=0).

### [Reversible CA Collider](reversible-ca-collider.md)
A tool to automatically catalog collisions of simple patterns in reversible cellular automata.

### [3D version of the Single Rotation simulator with smoothing](/singlerot-smooth/3d/singlerot-3d.html)
[![3D version of the Single Rotation simulator](/singlerot-smooth/images/singlerot-3d.png)](/singlerot-smooth/3d/singlerot-3d.html)

A 3-dimensional version of the above application, using WebGL for visualization. It displays world lines of the moving cells as 3-dimensional curves.

* Sources: [github.com/dmishin/singlerot-smooth](https://github.com/dmishin/singlerot-smooth), in the "3d" folder.
* [Blog post](http://dmishin.blogspot.com/2015/01/3d-single-rotation.html)
* [Demonstration video](http://youtu.be/XX4igr8ufeA)

### [Transforming an image using reversible CA rules](/image-revca/index.html)
What if a block reversible cellular automaton rule is applied to a raster image? The effect can be curious.
This simulator lets you watch the evolution of the image under a reversible rule. The rule is:

- If a 2x2 block of pixels contains 1 pixel of highly different color, then this block is rotated clockwise.

## [Cellular automata with 2 dimensions of time: a simulator](/t2dca/2dca.html)
[![](/t2dca/images/screenshot-150-60.png)](/t2dca/2dca.html)

Simulate elementary cellular automata with 1 spatial and 2 temporal dimensions.
Simulation result is displayed as a static 3D object, visualized with Three.js.
See also [blog post](http://dmishin.blogspot.com/2014/06/cellular-automata-with-2-temporal.html) about it.

# Vibeware

AI is a fantastic technology, a pinnacle of modern computer science.

It is incredibly useful. It also seems to be extremely destructive to programming as we know it. 
Is it for good or for bad? Who knows.

In any case, whether AI is a blessing or a curse, ignoring it will not make it go away.

I often use it to write small tools and experiments that I would be too lazy to write myself. Some of them are in this directory.
Are they worth publishing? I don't know, to be honest. It seems that the price of small, self-contained software tools has fallen incredibly low. Still, some of them might be interesting. Without much pride, I list them here:

## ReDocx: DOCX document compiler and decompiler 

A plain text language inspired by TeX, that compiles to DOCX documents. It is **not** a TeX to DOCX converter, but an entirely different language, tailored to reflect the features of the DOCX format naturally, while being easily editable as plain text. It is quite complete, supporting most features. In fact, it seems to be more powerful than Word itself, supporting LaTeX for math formulas, BibTeX bibliography lists, code blocks with syntax highlighting and more.

* [ReDocx Sources](https://github.com/dmishin/redocx)
* [ReDocx browser demo](./vibeware/redocx/) that runs directly in your browser thanks to Pyodide! (what a time to be alive)

## Hilbert pong
This game is an experiment in human learning and perception. The idea is simple: it is a game of 3D ball and bat game, where player tried to destroy blocks and not loose the ball. There is, however, a twist: the whole 3D volume of the game is mapped to the 2D screen using a pair of Hilbert curves. This gives an approximately-local mapping: balls ane blocks in the volume become more-or-less compact spots on the plane. 
Can a person learn to play it, effectively, learning the "see" the whole 3D volume? Who knows. I almost managed to. AI tools make writing simple experiments like this so easy!

* [Hilbert pong](./vibeware/hilbert-pong)
* [Hilbert pong sources](https://github.com/dmishin/hilbert-pong) (MIT)