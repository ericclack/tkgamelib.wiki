You can create a `world` object from the `Struct` class to store variables, then access them from any of your functions. Create a world object with the variables you want to use like this:

    world = Struct( level=1, gems_left=10 )

Then access them in your code like this:

    world.level
    world.gems_left

Here's an example of using variables within functions:

```
world = Struct( level=1, gems_left=10 )

def check_gems_collected():
  if world.gems_left == 0:
    next_level()

def collect_gem():
  world.gems_left = world.gems_left -1
```

You can also add variables to a sprite like this:

```
sprite = ImageSprite('my_images/face.gif')
sprite.score = 0
```

You can store anything in these variables, including numbers, strings, lists or even sprites.
