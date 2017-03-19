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

def move_sprite_up(event):
    sprite.move(0,-10)

def move_sprite_right():
    sprite.move(-1,0)

when_key_pressed('<space>', move_sprite)
when_key_pressed('b', move_sprite_up)
forever(move_sprite_right)

mainloop()
```