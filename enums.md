**This page contains information about all the enums in Termily. On every enum name, there will be a USE or NOT USE keyword behind it. If the keyword is USE, it means that the user will often use this enum in the game-making process. If the keyword is not used, it means that the user often does not need to use it.**

## text_prob_t (USE)

```c
typedef enum TextProb {
	UNDER_LINE,
	NONE
} text_prob_t;
```

This enum is use by the user to customize text properties. It contains 2 values

* The property that will make the text have an underline
* The property that won't affect the text in any way