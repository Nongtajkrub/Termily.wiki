**This page contains information about all the structures that the user can use in Termily. On every struct name, there will be a USE or NOT USE keyword behind it. If the keyword is USE, it means that the user will often create an instance of this structure to be used in the game-making process. If the keyword is not used, it means that the user will often use the premade instances of the struct in the game-making process. For example, the key_t struct will have premade instances. One of them is named "key_right." The user can just use this premade instance for detecting key presses on the right key on the keyboard.**


## termily_t (NOT USE)

```c
typedef struct Termily {
	bool should_run;
	u32 key_to_exit;
	int version[3];
} termily_t;
```

This struct will be used when initializing Termily with the initTermily function. This structure contains

* A boolean that will be used in the game main loop. (bool)
* A key that you want the user to press to exit your game (uint32_t)
* The version of Termily which is an array containing 3 numbers currently it contain 0 0 4 which mean version 0.04 (int[3])

## graph_t (USE)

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

## actor_t (USE)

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

## key_t (NOT USE)

```c
typedef struct Key {
	u32 key;
	bool press, made;
} key_t;
```

This struct is a struct that will be use mainly for user input handling. The struct contains

* The key that the user needs to check (uint32_t)
* Whether the key has been pressed (bool)
* The confirmation that the key_t struct has already been made is used mainly for error checking (bool)

## mouse_t (NOT USE)

```c
typedef struct Mouse {
	u32 key, x, y;
	bool press, made;
} mouse_t;
```

This struct will mainly be use for user mouse input handling. The struct contains

* The mouse key that the user needs to check (uint32_t)
* Whether the key has been pressed (bool)
* The confirmation that the mouse_t struct has already been made is used mainly for error checking (bool)

## sound_t (USE)

```c
typedef struct Sound {
	LPCSTR path;
	bool made;
} sound_t;
```

This struct will mainly be use for playing sounds. The struct contains

* The path to the sound file (LPCSTR)
* The confirmation that the sound_t struct has already been made is used mainly for error checking (bool)

## text_t (USE)

```c
typedef struct Text {
	char text[TEXT_SIZE];
	text_prob_t prob;
	u16 space_x, space_y;
	graph_t *graph;
	bool wrap, made;
} text_t;
```

This struct is mainly use for configuring and drawing text. The struct contains

* The text to draw to the screen has a maximum length of 64 (const char[64])
* The property of the text, for example, UNDER_LINE or NONE (text_prob_t)
* The spacing of the text defaults to 0 (uint16_t)
* The graph_t structure that the text will use to draw itself to the screen (graph_t*)
* Whether the text will wrap (bool)
* The confirmation that the text_t struct has already been made is used mainly for error checking (bool)




