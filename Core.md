# UPC2 Core Logic

The core logic can be found in `src/up.c`.  It is about to get a major overhaul, so this description is being left for the moment.

## TODO:

* Sort out upload/console state, and the passing of keyboard input to the serial output
* Protocol handling is clumsy, needs to be more easily extensible.  This also affects the [[front-end|FrontEnd]] argument parsing.
* The split `C-a` handling makes me (RMJ) nervous.
* It's currently the core logic that decides the console will be stdin/stdout, despite being able to support any file descriptor-based connection.  This should be the application's decision in the front-end.
