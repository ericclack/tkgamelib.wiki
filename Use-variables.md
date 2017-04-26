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

## Displaying variables

You can `print` variables to the Python Shell, this is useful when debugging but is not very visible to the game player:

```
def check_gems_collected():
  print(world.gems_left)
  if world.gems_left == 0:
    next_level()
```

Better to use the `show_variable` function to display the variable on the canvas. In order to keep this variable current you should add it to one of your event functions:

```
def follow_mouse():
    sprite.move_towards(mousex(), mousey(), 10)
    show_variable("Score", sprite.score)
```

If you have multiple variables that you want to display use the function `show_variables`, this takes a list of variables and displays them stacked in the top left of the screen. Watch out for all the brackets: you need to pass a list of (label, value) pairs.

```
def follow_mouse():
    sprite.move_towards(mousex(), mousey(), 10)
    show_variables([
        ("Score", sprite.score),
        ("Gems left", len(gems))
    ])
```