**This page will guide you through how to use Termily to make your first terminal game. Please visit the [structures](https://github.com/Nongtajkrub/Termily/wiki/structures) and [functions](https://github.com/Nongtajkrub/Termily/wiki/functions) page first before reading this page. This guide requires you to know C.**

## Coin Collecting Game

### Set up

```c
#include "termily.h"
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main(int argc, char* argv[]) {
    return 0;
}
```

First include termily.h for all the functionality of Termily. We are also going to include other header that we need for this game.

```c
#include "termily.h"

i16 score;
char text[64];
graph_t graph;
actor_t player;
actor_t coin;

int main(int argc, char* argv[]) {
    return 0;
}
```

Then we are going to define some variables. Now lest understand what all the variables are doing

* score - variable to store the player's score
* text[64] - Text buffer to display the player's score
* graph - Graphics struct used for rendering to the screen
* player - an actor representing the player
* coin - actor representing the coin

### Making window

```c
#include "termily.h"

i16 score;
char text[64];
graph_t graph;
actor_t player;
actor_t coin;

int main(int argc, char* argv[]) {
    makeGraph(&graph, 30, 15);

    return 0;
}
```

To make a window, we use the makeGraph function. In this example, we make a window with a width of 30 and a height of 15.

### Making actor

```c
#include "termily.h"
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

i16 score;
char text[64];
graph_t graph;
actor_t player;
actor_t coin;

int main(int argc, char* argv[]) {
    makeGraph(&graph, 30, 15);

    makeActor(&player, &graph, '+');
    makeActor(&coin, &graph, '0');
    
    return 0;
}
```

To make the actor, we use the makeActor function. In this example, we make the player actor look like a plus sign and the coin actor look like the number zero.

### Setting actor position

```c
#include "termily.h"
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

i16 score;
char text[64];
graph_t graph;
actor_t player;
actor_t coin;

int main(int argc, char* argv[]) {
    srand(time(NULL));
    makeGraph(&graph, 30, 15);

    makeActor(&player, &graph, '+');
    makeActor(&coin, &graph, '0');
    
    setPos(&player, 15, 7);
    setPos(&coin, rand() % (27 - 3 + 1) + 3, rand() % (13 - 3 + 1) + 3);

    return 0;
}
```

To set the actor's position, we use the function setPos. In this example, we set the actor-player position to around the middle of the screen, which is 15 X and 7 Y, and for the coin, we set it to a random X position that is between 3 and 27 and a random Y position that is between 3 and 13. 

### Main loop

```c
#include "termily.h"
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

i16 score;
char text[64];
graph_t graph;
actor_t player;
actor_t coin;

int main(int argc, char* argv[]) {
    srand(time(NULL));
    makeGraph(&graph, 30, 15);

    makeActor(&player, &graph, '+');
    makeActor(&coin, &graph, '0');
    
    setPos(&player, 15, 7);
    setPos(&coin, rand() % (27 - 3 + 1) + 3, rand() % (13 - 3 + 1) + 3);

    while (1) {
        Sleep(5);
    }   

    return 0;
}
```

Here, we are going to make a while loop. We recommend waiting a certain period of time after every iteration of the loop. In this example, we wait 5 milliseconds. The reason for waiting is that when we wait, we tend to have a lot more stability in how things are rendered.

### Checking player inputs

```c
#include "termily.h"
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

i16 score;
char text[64];
graph_t graph;
actor_t player;
actor_t coin;

int main(int argc, char* argv[]) {
    srand(time(NULL));
    makeGraph(&graph, 30, 15);

    makeActor(&player, &graph, '+');
    makeActor(&coin, &graph, '0');
    
    setPos(&player, 15, 7);
    setPos(&coin, rand() % (27 - 3 + 1) + 3, rand() % (13 - 3 + 1) + 3);

    while (1) {
        if (checkKeyDown(&key_up)) {
            player.y--;
        }
        if (checkKeyDown(&key_down)) {
            player.y++;
        }
        if (checkKeyDown(&key_left)) {
            player.x--;
        }
        if (checkKeyDown(&key_right)) {
            player.x++;
        }

        Sleep(5);
    }   

    return 0;
}
```

In the main loop, we are going to check for player input by using the checkKeyDown function. In this example, we use the up, down, right, and left keys to move around. For example if the up key is pressed, we are going to subtract the X position of the actor player by one. This will make the player move up.

### Checking collision

```c
#include "termily.h"
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

i16 score;
char text[64];
graph_t graph;
actor_t player;
actor_t coin;

int main(int argc, char* argv[]) {
    srand(time(NULL));
    makeGraph(&graph, 30, 15);

    makeActor(&player, &graph, '+');
    makeActor(&coin, &graph, '0');
    
    setPos(&player, 15, 7);
    setPos(&coin, rand() % (27 - 3 + 1) + 3, rand() % (13 - 3 + 1) + 3);

    while (1) {
        if (checkKeyDown(&key_up)) {
            player.y--;
        }
        if (checkKeyDown(&key_down)) {
            player.y++;
        }
        if (checkKeyDown(&key_left)) {
            player.x--;
        }
        if (checkKeyDown(&key_right)) {
            player.x++;
        }

        if (checkCollide(&player, &coin)) {
    	    setPos(&coin, rand() % (27 - 3 + 1) + 3, rand() % (13 - 3 + 1) + 3);
            score++;
        }

        Sleep(5);
    }   

    return 0;
}
```

To check the collision between the player and the coin, we will use the checkCollide function. In this case, if the player collides with the coin, we are going to change the position of the coin to a new random position and then increment the player's score by one.

### Drawing to the screen

```c
#include "termily.h"
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

i16 score;
char text[64];
graph_t graph;
actor_t player;
actor_t coin;

int main(int argc, char* argv[]) {
    srand(time(NULL));
    makeGraph(&graph, 30, 15);

    makeActor(&player, &graph, '+');
    makeActor(&coin, &graph, '0');
    
    setPos(&player, 15, 7);
    setPos(&coin, rand() % (27 - 3 + 1) + 3, rand() % (13 - 3 + 1) + 3);

    while (1) {
        if (checkKeyDown(&key_up)) {
            player.y--;
        }
        if (checkKeyDown(&key_down)) {
            player.y++;
        }
        if (checkKeyDown(&key_left)) {
            player.x--;
        }
        if (checkKeyDown(&key_right)) {
            player.x++;
        }

        if (checkCollide(&player, &coin)) {
    	    setPos(&coin, rand() % (27 - 3 + 1) + 3, rand() % (13 - 3 + 1) + 3);
            score++;
        }

        sprintf_s(text, sizeof(text), "score %d", score);
        drawText(&graph, text, 1, 1);
        drawActor(&player);
        drawActor(&coin);
        drawGraphic(&graph);
        clearScreen(&graph);

        Sleep(5);
    }   

    return 0;
}
```

To draw the player score to the screen, we will first format the text so it will be "score - {player score}" instead of just "{player score}". Then we are going to use the drawText function to present the text to the screen. Then we are going to use the drawActor function to present both actors to the screen, and then the drawGraphic function to finally draw everything that we presented on the screen. After all that, we are going to clear the screen, wait five milliseconds, and then go through the main loop again.

## End

You finish all the examples. Good luck with your terminal game-making journey. Goodbye.