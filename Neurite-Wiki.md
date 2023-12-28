# Neurite is a  recursive environment for thought.

Our project combines the Mandelbrot set with mind-mapping.

The idea is to utilize fractal mathematics as a tool for building interdisciplinary microcosms of personalized understanding.

While Neurite is currently a team of 2, there has been interest in the project, and so this wiki will serve as an attempt at providing clarity for anyone looking to jump down the rabbit hole that this project has become. 

It is a coding project, it is a philosophical endeavor, and it is an interactive digital artwork.

## The Fractal Terrain

To start, fractals are not familiar to all. In fact, I am often surprised at how little they are generally known given the magnitude of their importance to so many aspects of life. Yet so much is associated with them. To the credit of any skeptics of the topic, there are plenty of reasons for caution around these ideas, and for a number of reasons - there is an incredible level of precision that is lost via surface level analysis of the topic. Regardless, skeptics and enthusiasts alike can still overlook the profound depth fractals display. This in not just a superficial depth - they are not just mathematical curiosities; they're woven into the very fabric of our understanding and the universe itself.

To start, one essential concept is the idea of fractal dimension.

Essentially, rather than thinking about having a fixed number of dimensions, such as 1, 2, 3, etc. - one can consider the idea of having a decimal value dimension such as 1.585 dimensions - for example, the dimensionality of the famous Sierpinski triangle pictured below...

![Fractal_tree](https://github.com/satellitecomponent/Neurite/assets/129367899/31545258-4e6b-4baa-a984-9dcb4896206c)

From [this wiki](https://en.wikipedia.org/wiki/Sierpi%C5%84ski_triangle) on the Sierpinski Triangle, 

`"A Sierpinski Triangle is outlined by a fractal tree with three branches forming an angle of 120° and splitting off at the midpoints. If the angle is reduced, the triangle can be continuously transformed into a fractal resembling a tree."`

When looking at a tree, we can compare the shape of the trunk to its branches. We can think of each branch as a scaled down version of the same basic shape. In some sense, each branch acts as miniaturized, yet similar, version of the whole tree. Self-similarity is a defining ([though not required](https://www.youtube.com/watch?v=gB9n2gHsHN4&t=1s)) characteristic of fractals. The branches are like the repeating triangles in the Sierpinski Triangle. They follow a pattern that repeats across different scales. Each branch, and its subsequent branches, can be seen as smaller repetitions of the tree itself, akin to how each smaller triangle in the Sierpinski Triangle is a reduced version of the entire shape.

In the context of fractals, dimension is not a whole number (1, 2, 3...) but a fraction (hence fractal) that denotes how a structure can fill space more than a line (1D) but less than a solid surface (2D). The branches of a tree spread out in ways more complex than a line but in ways that don't fully occupy a plane or volume like integer dimension shapes. This is similar to the Sierpinski Triangle, where the pattern occupies more space than a single line but less than a full 2D area. 

This fractal characteristic is also at the essence of writing and the formation of habits. Just as repetition in fractals builds layers and complexity, so does repetition in writing strengthen memory and establish habit. Every action is a continuation of a thread that has been winding itself through time - since time. In this way, the fractal nature of trees and the Sierpinski Triangle becomes a metaphor for the patterns that shape our existence, illustrating how complexity arises from the simple act of repetition, both in nature and in human life.

for more, see [Stephen Wolfram](https://www.youtube.com/watch?v=fLMZAHyrpyo)

However, the "perfection" of computer generated fractals is not the same as what goes on in the "real" world. There are times when the conditions are right for patterns to emerge and complexify, and there are times when these basins of stability are lost. Fractals can be broken. This is a key aspect of what Neurite seeks to address in its future iterations. 

To demonstrate lets apply some randomness to our calculations of the iterative equation that generates Neurite's real time fractal rendering.

If you are interested in looking at the code, go to [mandelbrot.js](https://github.com/satellitecomponent/Neurite/blob/main/js/mandelbrot/mandelbrot_v1_0_1.js) and replace the current `mand_step` with the below,

```js
function mand_step(z, c) {
    // Randomly alter 'c' to introduce perturbations
    if (Math.random() < 0.1) { // 10% chance to alter
        c = c.plus(new vec2(Math.random() * 0.01 - 0.005, Math.random() * 0.01 - 0.005));
    }
    return z.cmult(z).cadd(c);
}
```

...this is a basic attempt at interjecting randomness into our calculation of the Mandelbrot set.

What we are doing is applying `Math.random()` to c in the formula [c = z^2 + c](https://www.youtube.com/watch?v=7MotVcGvFMg&t=1s), where both z and c are complex numbers.


here is what it looks like,

![Screenshot 2023-12-26 000209](https://github.com/satellitecomponent/Neurite/assets/129367899/04e0e83c-5dd3-4f57-ac2f-30d1660eb91a)


here is the original code representing [c = z^2 + c](https://www.youtube.com/watch?v=7MotVcGvFMg&t=1s) without randomness

```js
function mand_step(z, c) {
    return z.cmult(z).cadd(c);
}
```

And what it looks like in Neurite,

![Screenshot 2023-12-26 000400](https://github.com/satellitecomponent/Neurite/assets/129367899/df6f3ac4-f984-4cf4-a153-45ac26f6c6f6)

This is just the start of Neurite's wiki. The project is in need of extended documentation. Sadly, I have much less time to work on this lately, and so will have to release and update the wiki over time.
