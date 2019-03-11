The configuration file can be found in "C:/Users/username/.Tricky__ApplicationSupport/CLEO/Config.gini" if it's present, if not CLEO will use its default settings in stead.

You can edit the configuration file with the command
~~~bat
CLEO -configure
~~~
And that will allow you to see the configuration settings.

The config file is written in GINI format (GINI Is Not Ini. It's a very simplistic configuration format and very easy to write a parser for. Loads of programs of mine use it). Now I will not go into the deep of how GINI works exactly, but to say that everything in the [rem] block is ignored by the parser (this to allow comments) and [vars] is the block where the configuration takes place and it works as easily as <var>=<value>, yes.... that easy.

Now the variable names are case insensitive, the values are not, so there upper and lower case matter. If you have a configuration file so f****d up that CLEO can't use it anymore, just delete it, and CLEO goes back to its default settings.

Now this is what the default settings look like:
~~~sh
FOOTBACK=DGreen                                                                 
FOOTCOLOR=Black                                                                 
HEADBACK=DGreen                                                                 
HEADCOLOR=Black                                                                 
P80LBACK=Black                                                                  
P80LCOLOR=DGray                                                                 
QUITBACK=Black                                                                  
QUITCOLOR=LGreen                                                                
TEXTBACK=Black                                                                  
TEXTCOLOR=DGreen                                                                
~~~

Now every part of CLEO has a "COLOR" and a "BACK" suffix. "COLOR" means text color, and "BACK" is the background color, basically how terminals work since long before graphic interfaces became the standard. The standard PC color palette has 16 colors and these are the names you can use for them in CLEO

- Black
- DarkBlue/DBlue
- DarkGreen/DGreen
- DarkRed/DRed
- DarkCyan/DCyan
- DarkYellow/DYellow/Brown
- Gray/LGray/LightGray
- DGray/DarkGray
- Blue/LBlue/LightBlue
- Green/LGreen/LightGreen
- Red/LRed/LightRed/Pink
- Cyan/LCyan/LightCyan
- Yellow/LYellow/LightYellow
- White

Any other values will lead to errors.

And of course, what do all the sections refer to, well here they are, and just suffix them with COLOR and BACK and define them with the values above, to do your magic:

Var | What is it?
---|---
FOOT | Footing bar, the bar at the bottom of the terminal window
HEAD | Header bar, the bar at the top of the terminal window
QUIT | The color used to ask you the confirmation questions when you hit F10 to end CLEO
TEXT | The color of the text itself
P80L | "Position 80 Line". Back in the DOS era each line had 80 characters max, and the same went for terminal windows in Windows for a long time. In fact Windows 10 is the first Windows installment of which I know you can make wider terminal windows (Linux and Mac were of course much earlier with that. Windows is always falling behind. I miss my cool wallpapers I had on Mac, sob-sob). Because of that you are mostly recommended to try to keep your lines within 80 characters to assure readability without left-right scrolling. The P80L marks the 80th position for this reason ;)

