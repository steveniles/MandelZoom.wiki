This is a list of ways a program with the `.scr` filename extension can be called and what command-line arguments will be passed in.

Method of running screen saver | Command-line arguments
---|---
Double click the screen saver in Explorer | `/S`
Right click the screen saver in Explorer and select "Test" | `/S`
Click Control Panel's "Preview" button | `/s`
Windows runs the screen saver after idle timeout | `/s`
Control Panel runs the screen saver in the mini preview | `/p xxxxxxx`
Click Control Panel's "Settings..." button | `/c:xxxxxxx`
Right click the screen saver in Explorer and select "Configure" | (none)
...where xxxxxxx is a number representing a handle to a window/control.  
Notice that `/p` is followed by a space while `/c` is followed by a colon.  
See [this page](https://github.com/steveniles/MandelZoom/wiki/How-to-handle-Control-Panel's-command-line-arguments) for detailed information on what to do with the passed handles.