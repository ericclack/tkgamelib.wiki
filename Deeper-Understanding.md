## First some Python things

| Question | Answer | 
| -------- | ------ |
| What does this do? <br/>`a = 1+2` | That's easy, it sets a variable to the value of `1+2` which is `3`.
| What about <br/>`a = add(1,2)`    | Errm, the same thing? |
| Well what is `add`                | It's a *thing* that adds numbers? |
| Actually it is whatever we want it to be! Let's *define* it: <br/>`def add(a,b): return a+b` | OK, I see it is a thing that adds numbers now. |
| Yes, in Python these are called *functions*. | So I can create my own *functions*? |
| Yes, absolutely. Creating functions makes your code shorter and easier to read. But also it means we can *delay execution* | Delay *what*?! |

## Now in TKGameLib

Let's have a look at some of the code in an example. Open up `examples/catch1.py` in IDLE https://github.com/ericclack/tkgamelib/blob/master/examples/catch1.py

| Question | Answer | 
| -------- | ------ |
| When is the code in the function `shoot_balls` run? | Errm... I don't know. Is the answer somewhere in the line `forever(shoot_balls, 30)`? |
| Yes. The function definition following `def shoot_balls():` stores the code for later execution. The code is stored in the variable `shoot_balls`. | I thought `shoot_balls` was a function not a variable. |
| It's a variable that stores a reference to the function. What's the difference between <br/>`shoot_balls` and `shoot_balls()`? | Is one the variable and one the function? |
| Almost, one is the variable, which is a reference to the function, and one is a call of the function, actually running the code. | Is that why we don't include the brackets when we use the `forever` function? So that we don't actually run the code now, we just give `forever` a reference to the code to run later?
| Exactly |

## A bit more Python

| Question | Answer | 
| -------- | ------ |
| What does this do?  <br/>`import random` | It imports the module called `random` so that we can use it in our code. |
| How is it different to <br/>`from random import *` | I don't know. Does the star mean *everything*? |
| Yes, kind of. <br/>Can you match up these two uses of the `choice` method to the right import? <br/><br/>`colour = choice(['red', 'green', 'orange']` <br/>and <br/>`colour = random.choice['red', 'green', 'orange']` | Well one uses `choice` and the other uses `random.choice`. Why does one include the module name? |

