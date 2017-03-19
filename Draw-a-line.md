Use methods on the canvas to draw lines, like this:

```
import sys; sys.path.append('..')
from geekclub.pyscratch import *

create_canvas()

for x in range(0, 500, 4):
    canvas().create_line(x,0, 500-x,500)
```

If you have no sprites or events in your program then you don't need to call `mainloop()`.