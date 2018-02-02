## Making a sprite

First make your sprite using the ImageSprite class:

```
import sys; sys.path.append('..')
from geekclub.pyscratch import *

create_canvas()

sprite = ImageSprite('my_images/face.gif')
```

## Moving by x and y

You can move a sprite left/right and up/down with methods `move`, `move_towards` or `move_to`. Call these either from event handler functions or from a `forever` function. Here's an example that shows how:

```
import sys; sys.path.append('..')
from geekclub.pyscratch import *

create_canvas()

sprite = ImageSprite('my_images/face.gif')
sprite.pen_down()

def move_sprite():
    # Move right and down by 10 pixels
    sprite.move(10,10)

def move_sprite_to_middle():
    sprite.move_to(CANVAS_WIDTH/2, CANVAS_HEIGHT/2)

def follow_mouse():
    # Move 10 steps towards mouse
    sprite.move_towards(mousex(), mousey(), 10)

when_key_pressed('<space>', move_sprite)
when_key_pressed('m', move_sprite_to_middle)
forever(follow_mouse)

mainloop()
```

## Turning and moving along a bearing

You can turn your sprite left or right, and move forwards along an angle with methods `turn`, `turn_to` and `move_forward`. Here's an example:

```
import sys; sys.path.append('..')
from geekclub.pyscratch import *
  
create_canvas()
sprite = ImageSprite('images/face.gif')
sprite.pen_down()
sprite.turn_to(90)

def move_sprite(event):
    sprite.move_forward(5)
    
def turn_left(event):
    sprite.turn(-5)

def turn_right(event):
    sprite.turn(5)
        
when_key_pressed('<space>', move_sprite)
when_key_pressed('<Left>', turn_left)
when_key_pressed('<Right>', turn_right)

mainloop()
```