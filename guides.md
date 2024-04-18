**This page contains information about how to do certain things in Termily. Before reading this page, please visit the [functions](https://github.com/Nongtajkrub/Termily/wiki/functions) and [structs](https://github.com/Nongtajkrub/Termily/wiki/structures) page first. You will need to have a basic understanding of C since all the examples that will be on this page are mostly not valid C codes. If you want an example with a valid working C code, please visit the example page.**

## Graphic

### making window

<u>Note: The window width cannot be more than 480 and the height cannot be more than 270.</u>

To make a window, you will need to use the [graph_t struct](https://github.com/Nongtajkrub/Termily/wiki/structures#graph_t-use). To populate the [graph_t struct](https://github.com/Nongtajkrub/Termily/wiki/structures#graph_t-use), you will need to use the [makeGraph function](https://github.com/Nongtajkrub/Termily/wiki/functions#makegraph). While this [makeGraph function](https://github.com/Nongtajkrub/Termily/wiki/functions#makegraph) will populate the [graph_t struct](https://github.com/Nongtajkrub/Termily/wiki/structures#graph_t-use) in the process of doing so, it will also make a window for you.

```c
graph_t graphic;
makeGraph(&graphic, 30, 15);
```

Here we make a window with a width and height of 30 and 15.

### drawing window

After making a window, we also need to draw the window itself. To draw the window, you will use the [drawGraphic function](https://github.com/Nongtajkrub/Termily/wiki/functions#drawgraphic). This function will also draw everything that needs to be drawn to the screen. It will draw the actors, the texts, and more.

```c
drawGraphic(&graphic)
```

Here we are using the [graph_t struct](https://github.com/Nongtajkrub/Termily/wiki/structures#graph_t-use) we created earlier to draw everything to the screen.

## Actor

### making actor

To make an actor, you will need to use the [actor_t struct](https://github.com/Nongtajkrub/Termily/wiki/structures#actor_t-use). To populate the actor_t struct, you will need to use the [makeActor function](https://github.com/Nongtajkrub/Termily/wiki/functions#makeactor) .

```c
actor_t actor;
makeActor(&actor, &graphic, '*');
```

Here we make an actor that looks like this '*' and bound it to the graphic struct we created eariler.

### drawing actor

<u>Note: When we use the drawActor function we don't actually draw it to the screen. We just tell the graph_t struct we bound the actor to that this actor wants to draw itself.</u>

To draw an actor, we use the [drawActor function](https://github.com/Nongtajkrub/Termily/wiki/functions#drawactor).

```c
drawActor(&actor)
```

Here we are drawing the actor we created earlier.

### actor position

To set or change an actor's position, we use the [setPos function](https://github.com/Nongtajkrub/Termily/wiki/functions#setpos).

```c
setPos(&actor, 15, 7);
```

Here we are setting the position of the actor we created earlier to the X position of 15 and the Y position of 7.

### actor collision

To detect the collision between 2 actors, you will need to use the [checkCollide function](https://github.com/Nongtajkrub/Termily/wiki/functions#checkcollide).

```c
if (checkCollide(&actor, &another_actor)) {
	printf("Collide\n");
}
```

Here, we are checking if the actor we created earlier is colliding with any other new actor. If they collide, we will print out "Collide".

## Keyboard

### key down

To check the key-down event, you will need to use the [checkKeyDown function](https://github.com/Nongtajkrub/Termily/wiki/functions#checkkeydown) with a [key_t struct](https://github.com/Nongtajkrub/Termily/wiki/structures#key_t-not-use).

```c
if (checkKeyDown(&key_right))) {
	printf("Go right\n");
}
```

Here, we are checking if the user hit the right key on the keyboard by using the instance of [key_t struct](https://github.com/Nongtajkrub/Termily/wiki/structures#key_t-not-use) name "key_right." If the user does, we will print "Go right".

### key press

To check for key press events, you will need to use the [checkKeyPress function](https://github.com/Nongtajkrub/Termily/wiki/functions#checkkeypress) with a [key_t struct](https://github.com/Nongtajkrub/Termily/wiki/structures#key_t-not-use).

```c
if (checkKeyPress(&key_up))) {
	printf("Go up\n");
}
```

Here, we are checking if the user presses the up key on the keyboard by using the instance of [key_t struct](https://github.com/Nongtajkrub/Termily/wiki/structures#key_t-not-use) name "key_up" If the user does, we will print "Go up".

## Mouse

### mouse position

To get the X mouse position, you will need to use the [getMouseX function](https://github.com/Nongtajkrub/Termily/wiki/functions#getmousex) and for the Y mouse position, you will need to use the [getMouseY function](https://github.com/Nongtajkrub/Termily/wiki/functions#getmousey)


```c
u32 x = getMouseX();
u32 y = getMouseY();

printf("%d %d\n", x, y);
```

Here we are getting the position of the mouse and printing it out.

### mouse down

To check the mouse-down event, you will need to use the [checkMouseDown function](https://github.com/Nongtajkrub/Termily/wiki/functions#checkmousedown) with a [mouse_t struct](https://github.com/Nongtajkrub/Termily/wiki/structures#mouse_t-not-use).

```c
if (checkMouseDown(&mouse_right))) {
	printf("Click right\n");
}
```

Here, we are checking if the user hit the right mouse button by using the instance of [mouse_t struct](https://github.com/Nongtajkrub/Termily/wiki/structures#mouse_t-not-use) name "mouse_right". If the user does, we will print "Click right".

### mouse press

To check the mouse-press event, you will need to use the [checkMousePress function](https://github.com/Nongtajkrub/Termily/wiki/functions#checkmousepress) with a [mouse_t struct](https://github.com/Nongtajkrub/Termily/wiki/structures#mouse_t-not-use).

```c
if (checkMousePress(&mouse_left))) {
	printf("Press left\n");
}
```

Here, we are checking if the user press the left mouse button by using the instance of [mouse_t struct](https://github.com/Nongtajkrub/Termily/wiki/structures#mouse_t-not-use) name "mouse_left". If the user does, we will print "Press left".

## Sound

### making sound

<u>Note: When I said making sound, I meant making the sound_t struct.</u>

To make a sound, you will need to use the [sound_t struct](https://github.com/Nongtajkrub/Termily/wiki/structures#sound_t-use). To populate the sound_t struct, you will need to use the [makeSound function](https://github.com/Nongtajkrub/Termily/wiki/functions#makesound).

```c
sound_t sound;
makeSound(&sound, "path to your sound file");
```

Here, you will need to replace the path with your actual path to the sound file you want to use.

### playing sound

<u>Note: You should not use playSound for playing sounds with long durations.</u>

To play a sound, you will need to use the [playSound function](https://github.com/Nongtajkrub/Termily/wiki/functions#playsound).

```c
playSound(&sound); 
```

Here we are playing the sound we created earlier.