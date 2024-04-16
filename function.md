**This page contains information about all the function that the user can use in Termily.**

## Graphic

### makeGraph  

```c
void
makeGraph(graph_t *graph, u32 w, u32 h);
```

This function is use to populate the graph_t structure with data and to create a window. It takes 3 arguments

* A pointer to a graph_t struct (graph_t*)
* The width of your window (uint32_t)
* The height of your window (uint32_t)

### drawGraphic

```c
void
drawGraphic(graph_t *graph);
```

This function is use to draw everything to the screen. It takes in 1 argument

* A pointer to a graph_t struct (graph_t*)

### clearScreen

```c
void
clearScreen(graph_t *graph);
```

This function is use to clear the screen. It takes in 1 argument
 
* A pointer to a graph_t struct (graph_t*)

### drawText

```c
void
drawText(graph_t *graph, const char* TEXT, u32 x, u32 y);
```

This function is used to draw text to the screen. It takes 4 arguments

* A pointer to a graph_t struct (graph_t*)
* The text that you want to display on the screen
* The X position of the text
* The Y position of the text