You can use functions `askstring` or `askinteger` to get user input. Call these after your `create_canvas()` call. Here's an example from `examples/star_field.py`:

```
from packages import *

create_canvas()

STARS = []
MAX_STARS = askinteger("Question", "How many stars?") or 100

mainloop()
```

In this example if the user clicks Cancel then MAX_STARS is set to 100.
