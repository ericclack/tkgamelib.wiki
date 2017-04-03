You can use functions `askstring` or `askinteger` to get user input. Call these after your `create_canvas()` call. Here's an example from `examples/star_field.py`:

```
import random, time, sys
sys.path.append('..')
from geekclub.pyscratch import *

create_canvas()

STARS = []
MAX_STARS = askinteger("Question", "How many stars?") or 100
```

In this example if the user clicks Cancel then we use 100 for the STAR_FIELD.