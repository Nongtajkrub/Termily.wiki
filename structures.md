**This page contains information about all the structures that the user can use in Termily.**

### graph_t

```c
typedef struct Graphic {
	u32 w, h;
	char win[MAX_H][MAX_W];
	bool made;
} graph_t;
```

This struct is a struct that will be used mainly for rendering things on the screen. The struct contains

* The width and the height of the window (uint32_t)
* The buffer that store data that will later be render to the window (char**)
* The confirmation that the graph_t struct has already been made is used mainly for error checking (bool)

### actor_t

```c
typedef struct Actor {
	i32 x, y;
	char charac;
	graph_t *graph;
	bool made;
} actor_t;
```

This struct is a struct that will be used mainly for entity handling. The struct contains

* The position of the actor on the screen (int32_t)
* What will the actor look like (char)
* The graph_t structure that the actor will use to draw itself to the screen (graph_t*)
* The confirmation that the actor_t struct has already been made is used mainly for error checking (bool)

### key_t

```c
typedef struct Key {
	u32 key;
	bool press;
} key_t;
```

This struct is a struct that will be used mainly for user input handling. The struct contains

* The key that the user needs to check (uint32_t)
* Whether the key has been pressed (bool)

_Some key_t have already been premade for the user; for example, the key_t for up, down, right, and left keys have already been premade._