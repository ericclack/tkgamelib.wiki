To run the code below first create a new file in IDLE and save it to the `geekclub/my_work` directory. Then enter the code you see below and run with F5.

----

You can draw lines, ovals, rectangles, text and more on the canvas like this:

```
import sys; sys.path.append('..')
from geekclub.pyscratch import *

create_canvas()

canvas().create_oval(0,0, 100,100)
canvas().create_oval(20,20, 30,30)
canvas().create_oval(80,20, 70,30)
canvas().create_line(30,80, 70,80)
```

Or use loops to make more interesting, repeating patterns:

```
import sys; sys.path.append('..')
from geekclub.pyscratch import *

create_canvas()

for x in range(0, 500, 4):
    canvas().create_line(x,0, 500-x,500)
```

Add colour by specifying `fill`:

```
canvas().create_oval(0,0, 100,100, fill=random_colour())
canvas().create_oval(20,20, 30,30, fill='#ffff00')
canvas().create_oval(80,20, 70,30, fill=hsv_to_hex(.5,1,1))
canvas().create_line(30,80, 70,80, fill='white')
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

You can also combine multiple shapes into a single sprite using the `tag` parameter:

```
canvas().create_oval(0,0, 100,100, tag="face")
canvas().create_oval(20,20, 30,30, tag="face")
canvas().create_oval(80,20, 70,30, tag="face")
canvas().create_line(30,80, 70,80, tag="face")
face = Sprite("face")
face.centre()
```