# Welcome to the BarelangFC-Tunning wiki!
***
## Now that you have a computer and a development robot (or simulation environment), we will try to tell you how to tunning the robot

### The first thing to do is to open a terminal on ubuntu

```
Ctrl+Alt+t
```
```
cd <open robot folder>
```
```
cd Player
```
```
cd Lib
```
If you have entered into the Lib folder, then we enter the file ; `Dynamixel.lua` by entering writing;

```
xdg-open Dynamixel.lua
```

Then we change the program.                                                                

 Which was originally like this;
```
9. function open(ttyname, ttybaud)
10. if (not ttyname) then
11.    local ttys = unix.readdir("/dev");
12.     for i=1,#ttys do
13.	 if (string.find(ttys[i], "tty.usb") or
14.	  string.find(ttys[i], "ttyUSB")) then
15.	    ttyname = "/dev/ ..ttys[i];
16.	    break;
17.	     end
18.      end
19.   end
20.   assert(ttyname, "Dynamixel tty not found");
   
   ```

Be like this;

```
9.function open(ttyname, ttybaud)
10.   if (not ttyname) then
11.       ttyname = "/dev/CM730";
12.      end
13.	assert(ttyname, "Dynamixel tty not found");
14
15.	   
16.	   
17.	   
18.    
19.   
20.   
```
```
Press Ctrl+s. then Exit in program
```
```
cd ..
```
```
./kill.sh
```

### Now we will try to turn on the robot and guide the robot

```
lua run_dcm.lua
```
Turn ON servo switch
```
lua run_setup.lua 
```

`  press 8  `



To adjust the front and back balance on the robot. simply press;

`  press (-) for back
and (+) for front  `
 
`  press (0) to save  `

  `Ctrl+c in terminal to turn off the robot and turn off servo switch  `

### How to set the robot legs
```
clear
```
```
cd Config
```
```
cd Kick
```
```
xdg-open Config_OP_Kick.lua
```
### How to set up a robot's footsteps
```
cd ..
```
```
cd Walk
```
```
xdg-open Config_OP_Walk.lua
```
