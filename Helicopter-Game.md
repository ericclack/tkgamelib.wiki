(rough notes)

## Step 1 - Fly a helicopter

Find or draw a helicopter, aim for a sprite that's about 100px across. 

Save it as a GIF to `my_work/my_images`

Create a new game from the template `new-game-template.py` and load your picture into a new `ImageSprite` object. Set it's speed_x to a small positive int, like 2 -- this is how fast it will move across the screen.

Now add two event handlers:

1. thrust by pressing space
2. forever flying

Now add the code for these two events:

In thrust you can change the sprite's speed_y (how fast it moves up and down)

In fly you can call sprite.move_with_speed, and decrease speed_y to simulate gravity.

Run your code and take your helicopter for its first flight!