## The Problem
Sprite sheets often come in multiple rows like so:
![Multi-row](http://c2.glitch.bz/items/2012-12-06/npc_cooking_vendor__x1_walk_right_png_1354831603.png)

However, with our CSS method of animating them, it only works for a single row

## The Solution
It's so use photoshop to convert it. It's one of those things that's conceptually obvious what we're trying to do, but needlessly tedious to execute.

## Instructions

1. Take note of the width and height of the full sprite sheet. In the picture above, that's 

```
width:  756px
height: 920px
```
* Open the multi row image in one window
* Open a new image and set the canvas size to the `width * numberOfRows` and `height / numberOfRows`
* Place guides at every x number of pixels to divide your empty canvas into 8 parts `right click, place a guide..., drag that guide to 378px, repeat for 756px, 1134px and so forth`
* crop the original image out to get 756px * 230px starting from the top left corner
* drag that layer over to the empty canvas and place it right in the middle of the guide
* rinse and repeat for the rest of the rows