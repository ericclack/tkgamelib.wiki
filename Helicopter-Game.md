(rough notes)

## Fly a helicopter

### First create a new file for your python game code

Make a copy of the template `new-game-template.py` and call it `helicopter1.py`

### Step 1 -- create your sprite

Find or draw a helicopter, aim for a sprite that's about 100px across. 

Save it as a GIF to `my_work/my_images`

Load your picture into a new `ImageSprite` object. 

Set it's speed_x to a small positive int, like 2 -- this is how fast it will move across the screen.

### Step 2 -- your event handlers

Add two event handlers:

1. thrust by pressing space: `when_key_pressed(<space>, thrust)`
2. forever flying: `forever(fly)`

### Step 3 -- the control functions

Add the code for these two events:

In `thrust` you can change the sprite's `speed_y` (how fast it moves up and down)

In `fly` call `sprite.move_with_speed()`, and decrease `speed_y` to simulate gravity.

### Now test

Run your code and take your helicopter for its first flight!