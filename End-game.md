# Customise End Game sequence

If you call `end_game()` in your game, then you get a brief message on screen (with `banner`) and the game terminates and the canvas window is closed 2 seconds later.

You can change this, so that your own end game sequence is played, or to add the option to restart.

You can see a working example in [howto/end_game1.py](../../blob/master/howto/end_game1.py).

In summary:

* Create your own function for your end game sequence
* Pass this function to `end_game` e.g. `end_game(fn=my_end_game)`
* In this function all `forever` functions will be paused, you can restart any of them with `resume_forever(name_of_fn)`
* You can create new forever events, and kill them later with `kill_forever(name_of_fn)`
* When you call `restart_game()` all forever events will be restarted