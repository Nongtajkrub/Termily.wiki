**This page contains information about all the function that the user can use in Termily.**

## Graphic

### graph_makeGraph  

```c
void
graph_makeGraph(graph_t *graph, u32 w, u32 h);
```

This function is use to populate the graph_t structure with data and to create a window. It takes 3 arguments

* A pointer to a graph_t struct you want to populate (graph_t*)
* The width of your window (uint32_t)
* The height of your window (uint32_t)

### graph_drawGraphic

```c
void
graph_drawGraphic(graph_t *graph);
```

This function is use to draw everything to the screen. It takes in 1 argument

* A pointer to a graph_t struct (graph_t*)

### graph_clearScreen

```c
void
graph_clearScreen(graph_t *graph);
```

This function is use to clear the screen. It takes in 1 argument
 
* A pointer to a graph_t struct (graph_t*)

### graph_setColor

```c
void
graph_setColor(graph_t *graph, const char* COLOR); 
```

This function is use to change the color of the window. It takes 2 arguments

* A pointer to a graph_t struct (graph_t*)
* The color in ASCII color escape sequences (const char*)

## Actor

### actor_makeActor

```c
void
actor_makeActor(actor_t *actor, graph_t *graph, char charac);
```

This function is use to populate the actor_t structure with data and to create a window. It takes 3 arguments.

* A pointer to an actor_t struct you want to populate (actor_t*)
* A pointer to a graph_t struct (graph_t*)
* What do you want your actor to look like (char)

### actor_setPos

```c
void
actor_setPos(actor_t *actor, i32 x, i32 y);
```

This function is used to set the position of an actor. It takes in 3 arguments

* A pointer to an actor_t struct (actor_t*)
* The X position is where you want the actor to be. (int32_t)
* The Y position is where you want the actor to be. (int32_t)

### actor_drawActor

```c
void
actor_drawActor(actor_t *actor);
```

This function is use to present the actor to the graphic structure, not draw it. To draw it, you will need to use the drawGraphic function. The drawActor function takes in 1 argument

* A pointer to an actor_t struct (actor_t*)

### actor_checkCollide

```c
bool
actor_checkCollide(actor_t *actor1, actor_t *actor2);
```

This function is use to check whether an actor has collided with any other actor. It takes 2 arguments

* The first actor that you want to check collision
* The second actor that you want to check collision

### actor_keepActorInWin

```c
void
actor_keepActorInWin(actor_t *actor);
```

This function is use to stop an actor from going outside the window. It takes 1 argument

* A pointer to an actor_t struct (actor_t*)

## Key

### key_checkKeyDown

```c
bool 
key_checkKeyDown(key_t *key);
```

This function use to checks when a keydown event occurs on a certain key. It takes 1 argument

* A pointer to the key_t structure of the key you want to check (key_t*)

### key_checkKeyPress

```c
bool
key_checkKeyPress(key_t *key);
```

This function use to checks when a keypress event occurs on a certain key. It takes 1 argument

* A pointer to the key_t structure of the key you want to check (key_t*)

### key_makeKey

```c
void
key_makeKey(key_t *key, u32 checK_key);
```

This function is use to populate the key_t structure with data. It takes in 2 arguments

* A pointer to the key_t structure (key_t*)
* What key do you want that struct to relate to (uint32_t)

## Mouse

### mouse_getMouseX

```c
u32
mouse_getMouseX();
```

This function use to get the position of the X mouse. It return the X mouse position.

### mouse_getMouseY

```c
u32
mouse_getMouseY();
```

This function use to get the position of the Y mouse. It return the Y mouse position.

### mouse_checkMouseDown

```c
bool
mouse_checkMouseDown(mouse_t *mouse);
```

This function use to checks when a mousedown event occurs on the left or the right key. It takes 1 argument

* A pointer to the mouse_t structure of the key you want to check (mouse_t*)

### mouse_checkMousePress

```c
bool
mouse_checkMousePress(mouse_t *mouse);
```

This function use to checks when a mousepress event occurs on the left or the right key. It takes 1 argument

* A pointer to the mouse_t structure of the key you want to check (mouse_t*)

## Sound

### sound_makeSound

```c
void
sound_makeSound(sound_t *sound, LPCSTR path);
```

This function is use to populate the mouse_t structure with data. It takes 2 arguments.

* A pointer to the sound_t structure you want to populate (sound_t*)
* The path to your sound file (LPCSTR)

### sound_playSound

```c
void
sound_playSound(sound_t *sound); 
```

This function is use to play a sound. It takes in 1 argument

* A pointer to the sound_t structure you want to play (sound_t*)

## Text

### text_makeText

```c
void
text_makeText(
	text_t *text,
	const char TEXT[TEXT_SIZE],
	text_prob_t prob,
	graph_t *graph
	);
```

This function is use to populate the text structure with data. It takes 4 arguments.

* A pointer to a text_t struct (text_t*)
* The maximum length for text is 64 (const char[64]).
* The text property currently has two properties: UNDER_LINE and NONE (text_prob_t).
* A pointer to a graph_t struct (graph_t*)

### text_changeText

```c
void
text_changeText(text_t *text, const char* NEW_TEXT);
```

This function is use to change the text in a text_t struct. It takes in 2 arguments

* A pointer to a text_t struct (text_t*)
* The maximum length for text is 64 (const char*)

### text_changeSpaceX

```c
void
text_changeSpacingX(text_t *text, u8 new_space);
```

This function is use to change the spacing of text on the X axis. It takes in 2 arguments

* A pointer to a text_t struct (text_t*)
* The new spacing you want to change to (uint8_t)

### text_changeSpaceY

```c
void
text_changeSpacingY(text_t *text, u8 new_space);
```

This function is use to change the spacing of text on the Y axis. It takes in 2 arguments

* A pointer to a text_t struct (text_t*)
* The new spacing you want to change to (uint8_t)

### text_setWrap

```c
void
text_setWrap(text_t *text, bool value);
```

This function changes whether you want the text to wrap or not. It takes two arguments.

* A pointer to a text_t struct (text_t*)
* Whether you want the text to wrap (bool)

### text_drawText

```c
void
text_drawText(text_t *text, u32 x, u32 y);
```

This function is use to draw text to the screen. It takes 4 arguments

* A pointer to a text_t struct (text_t*)
* The X position of the text (uint32_t)
* The Y position of the text (uint32_t)