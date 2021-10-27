# Welcome to the BarelangFC-Tunning wiki!
***
Now that you have the development computer and robot (or simulated environment), we will try to tell the robot tunning

The first thing to do is:

`Open the robots folder`
 

then go into the folder; ` "Lib" `


Next we will start compiling the file by writing
;

```
make clean
```
After that, write again;

```
make setup_op
```
*after that we get out of the `Lib` folder. After that go into the `Player` Folder.

*after that we go back into the `Lib` folder but what is in the `Player` folder.

*if you have entered into the Lib folder, then we enter the file ; `Dynamixel.lua` by entering writing;

```
xdg-open Dynamixel.lua
```

After we have entered the Dynamixel file then we change the program a little in it.

first, we pay attention to the program on line `11` to `18`, we give comments or marks, so that the program does not run. by putting a ` -- ` in front of the sentence. except on line `15`

Then on line `15` which was not commented earlier. We look at the sentence `ttyname /dev/` then we change it or we add it to ` ttyname /dev/CM730"; `






 