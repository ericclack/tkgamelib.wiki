Use methods on the canvas to draw lines, like this:

```
import sys; sys.path.append('..')
from geekclub.pyscratch import *

create_canvas()

for x in range(0, 500, 4):
    canvas().create_line(x,0, 500-x,500)
```

If you have no sprites or events in your program then you don't need to call `mainloop()`.

There are lots of drawing methods on the canvas, find out more on these sites:
* http://infohost.nmt.edu/tcc/help/pubs/tkinter/web/canvas.html
* http://effbot.org/tkinterbook/canvas.htm

## Make a sprite from a shape

If you want to move your shape around the screen, then you can make a sprite from it:

```
o = canvas().create_oval(0,0, 40,40)
sprite = Sprite(o)
sprite.centre()
```

