You move a sprite with methods `move`, `move_towards` or `move_to`. Call these either from event handler functions or from a `forever` function.

```
import sys; sys.path.append('..')
from geekclub.pyscratch import *

create_canvas()

sprite = ImageSprite('my_images/face.gif')
sprite.pen_down()

def move_sprite(event):
    # Move right and down by 10 pixels
    sprite.move(10,10)

def move_sprite_to_middle(event):
    sprite.move_to(CANVAS_WIDTH/2, CANVAS_HEIGHT/2)

def follow_mouse():
    # Move 10 steps towards mouse
    sprite.move_towards(mousex(), mousey(), 10)

when_key_pressed('<space>', move_sprite)
when_key_pressed('m', move_sprite_to_middle)
forever(follow_mouse)

mainloop()
```