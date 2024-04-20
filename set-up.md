**This page contains information about how to set up your project correctly and how to compile it.**

## Set up

First, you need to download the latest version of Termily. You can do this on the [realease page](https://github.com/Nongtajkrub/Termily/releases/tag/0.02-pre_alpha). Go ahead and download the file called termily.rar. After downloading, make a new folder, put the downloaded file into the folder, and then extract the downloaded file. After extracting the file, your folder structure should now be similar to this. 

Folder  
│  
├───termily.rar  
├───Termily  
└───termily.h  

You can now just delete the termily.rar file you downloaded.

Folder  
│  
├───Termily  
└───termily.h  

You can add your own structure file, for example, main.c or app.c.

Folder  
│  
├───Termily  
├───main.c  
└───termily.h  

Then you can program your game in your source file.

## Compiling

To compile your game, you will also need to compile other source files in the Termily library (_this will change the feature_). You will also need to link with winmm. Before compiling, make sure that you are in the main directory of your project. For this example, I will use the GCC compiler, but you can also use other compilers.

```
gcc Termily/Graphic/graphic.c Termily/Actor/actor.c Termily/Key/key.c Termily/Mouse/mouse.c Termily/Sound/sound.c Termily/Text/text.c (your main c file) -o (your exe name) -lwinmm 
```

But we also recommend using CMake to compile your project; this will make it easier. I will have a guide on how to do this in the feature.