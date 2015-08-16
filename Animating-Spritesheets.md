## Animating Sprite Sheets
* You need a sprite sheet `<sheet>` first, but the sprites need to be in one row for this method to work
* To generate more spritesheets, check this out [SWF to PNG Spritesheet Generator](https://fermmm.wordpress.com/2011/02/04/swf-spritesheet-creator/)
* Take note of the height of the sprite sheet `<height>` width of the full sprite sheet `<width>` and the number of times your character appears `<num>`
* To get it to animate your code should look like
```
width: <width>/<num>px;
height: <height>px;
background-repeat: no-repeat;
background-image: url("../img/<sheet>");

-webkit-animation: play .8s steps(<num>) infinite;
        animation: play .8s steps(<num>) infinite;
}

@-webkit-keyframes play {
from { background-position:    0px; }
 to { background-position: -<width>px; }
}

@keyframes play {
from { background-position:    0px; }
 to { background-position: -<width>px; }
}
```