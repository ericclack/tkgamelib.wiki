(Work in progress)

Create your sprite object from the different image costumes and use `tag` to join them all together under a common tag name:

```
img1 = PhotoImage(file="my_images/face.gif")
img2 = PhotoImage(file="my_images/face2.gif")
elt1 = canvas().create_image(100,100, image=img1, tag="face")
elt2 =canvas().create_image(100,100, image=img2, tag="face")
sprite = Sprite("face")
```

Now you can do this:

```
sprite.switch_costume()
```