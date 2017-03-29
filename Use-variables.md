You can create a `world` object from the `Struct` class to store variables, then access them from any of your functions:

```
world = Struct( level=1, gems_left=10 )

def check_gems_collected():
  if world.gems_left = 0:
    next_level()

def collect_gem():
  world.gems_left = world.gems_left -1
```

