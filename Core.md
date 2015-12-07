# Upc2 Core

## Core Structures

The primary system structure is the system context, defined in `include/upc2/up.h`:

```
typedef struct up_context_struct {
    up_bio_t      *bio;
    int            cur_arg;
    int            ttyfd;
    int            ttyflags;
    struct termios tc;
    int            logfd;
    int            control_mode;
    int            console_mode;
} up_context_t;
```

The `bio` field is a pointer to the [[back-end structure|BackEnd]].  All communications with the target device should go through this structure.

`cur_arg` is used by the core logic as an index into the array of [[parsed arguments|FrontEnd]] it is given.  Nothing outside the core should fiddle with it.

The fields `ttyfd`, `ttyflags` and `tc` are all associated with the console.  `ttyfd` is the file descriptor that should be used for console communications; it has been appropriately doctored to avoid translational problems.  The other fields should be left alone; they contain the original state of the console which is restored when upc2 exits.

`logfd` is the file descriptor of the log file for output, or -1 if there is no log file.  Logging is for serial output, and generally only needs to be done by the core code.

`control_mode` is a flag used to catch console escape sequences.  The flag is set if the last character read from the console was `C-a`.

Finally, `console_mode` is a flag controlling the behaviour of the core logic.  If set, the core logic will not call the protocol transfer function for the current boot stage, but simply pipes console input through to the back-end output.  If clear (i.e. in upload mode), the transfer function is called.

## Core Logic

The core logic is implemented by the function `up_become_console()` in `src/up.c`.  It makes certain assumptions about the state of the system when it is called:

* All of the files to be uploaded have been opened, and their file descriptors stored in the `fd` field of the relevant `up_load_art_t` entry.
* All of the protocols (that will be used) have been initialised.

Processing then proceeds in three stages.

## TODO:

* Sort out upload/console state, and the passing of keyboard input to the serial output
* The split `C-a` handling makes me (RMJ) nervous.
* It's currently the core logic that decides the console will be stdin/stdout, despite being able to support any file descriptor-based connection.  This should be the application's decision in the front-end.
