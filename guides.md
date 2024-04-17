**This page contains information about how to do certain thing in Termily. Before reading this page pls visit the functions and structs page first. You will need to have basic understanding of C since all the example that will be in this page are mostly not valid C code. If you want and example with valid working C code pls visit the example page.**

## Making window

To make a window you will need to use the graph_t struct. To populate the graph_t struct you will need to use makeGraph function. While this makeGraph function will populate the graph_t struct in the process of doing so it will also make a window for you.

```c
graph_t graphic;
makeGraph(&graphic, 30, 15);
```

Here we make a window with the width and height of 30 and 15.

## Making actor

To make an actor you will need to use the actor_t struct. To populate the actor_t struct you will need to use makeActor function.

```c
actor_t actor;
makeActor(&actor, &graphic, '*');
```

Here we make an actor that look like this '*'. We bind it to a graphic struct.

## Drawing actor

To draw and actor we use the drawActor function. One thing to note here is that when we use the function we dont actually draw it to the screen. We just tell the graph_t struct we binded the actor to that this actor want to draw itself.

```c
drawActor(&actor)
```

Here we are drawing the actor that is pass into the drawActor argument.