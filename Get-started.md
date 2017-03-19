Getting started
===============

Every program you create must include at least these three actions to work properly:

1. Import the geekclub library -- and you probably need to adjust the `sys.path` so that your program can find the module.
2. Create the canvas with `create_canvas()`
3. Call to `mainloop()` at the end of your program, to draw your sprites and process your events.

Here's an example:

```
# 1, Import the library
import sys; sys.path.append('..')
from geekclub.pyscratch import *

# 2, Create the canvas  
create_canvas()

# Your own program code here
sprite = ImageSprite('my_images/face.gif')
sprite.pen_down()

def move_sprite(event):
    sprite.move(10,10)

when_key_pressed('<space>', move_sprite)

# 3, Finally, the main program loop
mainloop()
```