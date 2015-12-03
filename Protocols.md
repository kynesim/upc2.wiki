# Protocols

## Implementation Notes for New Protocols

The mechanisms for protocol handling need streamlining to make adding new protocols less fiddly.  This page is a description of what currently happens; expect it to change.

A new protocol needs to be inserted in the [[front-end parameter parsing|FrontEnd]]; just `strcmp()` it's name in the appropriate place and create a new `UP_PROTOCOL_` constant to represent it.   Then add a call to the protocol's handler function in the [[core function|Core]] `up_operate_console()` where the protocol state machines are run.

The protocol handler function should take the system context as a parameter, so that it can use whichever [[back-end|BackEnd]] has been selected without further ado.  It should also take an `up_load_arg_t` parameter containing the settings for this boot stage.  The file to upload will already have been opened for reading, and its file descriptor stored in the load argument.  If the protocol cares about input from the back-end, it should also take a buffer and byte count of the bytes read in by the core code, data which has already been written to the console and logged.

Procotol handler functions should only talk to the back-end using the `up_bio_t` object in the system context, for example through `ctx->bio->write()` or `ctx->bio->safe_write()`.

Protocol handler functions should use the file descriptor `ctx->ttyfd` to communicate with the console.  Future versions may allow for dynamically redirecting console input and output, and using `ctx->ttyfd` proofs the code against that.  The utility function `utils_safe_printf()` already does this.  Error messages should of course be written to stderr as usual.

## Supported Protocols

upc2 currently supports two upload protocols: grouch and xmodem.

### Grouch

Grouch is a very simple upload protocol that has been used in-house for years.  It goes like this:

* The target system sends the six characters `*LOAD*` to indicate that it is ready to upload.
* The host system (upc2) sends a `*` character for synchronisation.
* The host system sends the image length in bytes as a four byte quantity, big-endian.
* The host system sends the image.
* The host system sends a four byte checksum, big-endian.

The checksum is the sum of the bytes of the image only, i.e. not including the initial `*` and image length.

### XModem

upc2 handles XMODEM and XMODEM/CRC.  For more details on the protocol, see the XMODEM/YMODEM reference at <http://pauillac.inria.fr/~doligez/zmodem/ymodem.txt>