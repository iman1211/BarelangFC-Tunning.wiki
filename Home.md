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
*after that we get out of the `Lib` folder.by writing 
 `cd ..`

*after that we go back into the `Lib` folder but what is in the `Player` folder.by writing
`cd Player`

*if you have entered into the Lib folder, then we enter the file ; `Dynamixel.lua` by entering writing;

```
xdg-open Dynamixel.lua
```

After we have entered the Dynamixel file then we change the program a little in it.

Then pay attention to line `9` to `20`.

Then we change the program.                                                                

 which was originally like this;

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
function open(ttyname, ttybaud)
   if (not ttyname) then
      --local ttys = unix.readdir("/dev");
      --for i=1,#ttys do
	-- if (string.find(ttys[i], "tty.usb") or
	  --string.find(ttys[i], "ttyUSB")) then
	    ttyname = "/dev/CM730";
	    --break;
	 --end
     -- end
   end
   assert(ttyname, "Dynamixel tty not found");
```





 