**This page contains information about how to do certain things in Termily. Before reading this page, please visit the functions and structs page first. You will need to have a basic understanding of C since all the examples that will be on this page are mostly not valid C codes. If you want an example with a valid working C code, please visit the example page.**

## Graphic

### making window

To make a window, you will need to use the graph_t struct. To populate the graph_t struct, you will need to use the makeGraph function. While this makeGraph function will populate the graph_t struct in the process of doing so, it will also make a window for you.

```c
graph_t graphic;
makeGraph(&graphic, 30, 15);
```

Here we make a window with a width and height of 30 and 15.

### drawing window

After making a window, we also need to draw the window itself. To draw the window, you will use the function drawGraphic. This function will also draw everything that needs to be drawn to the screen. It will draw the actors, the texts, and more.

```c
drawGraphic(&graphic)
```

Here we are using the graph_t struct we created earlier to draw everything to the screen.

## Actor

### making actor

To make an actor, you will need to use the actor_t struct. To populate the actor_t struct, you will need to use the makeActor function.

```c
actor_t actor;
makeActor(&actor, &graphic, '*');
```

Here we make an actor that looks like this '*'. We bound it to a graphic structure.

### drawing actor

To draw an actor, we use the drawActor function. One thing to note here is that when we use the function, we don't actually draw it to the screen. We just tell the graph_t struct we bound the actor to that this actor wants to draw itself.

```c
drawActor(&actor)
```

Here we are drawing the actor we created earlier.

### actor position

To set or change an actor's position, we use the setPos function.

```c
setPos(&actor, 15, 7);
```

Here we are setting the position of the actor we created earlier to the X position of 15 and the Y position of 7.

### actor collision

To detect the collision between 2 actors, you will need to use the function checkCollide.

```c
if (checkCollide(&actor, &another_actor)) {
	printf("Collide\n");
}
```

Here, we are checking if the actor we created earlier is colliding with any other new actor. If they collide, we will print out "Collide".