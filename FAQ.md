### The console key does not open the console. How to fix?
This is a side effect of the move to SDL.
Start the game once with the command line parameter: `+set in_kbd german`

Current supported layouts are: `english` `french` `german` `italian` `spanish` `turkish`

If your layout is not supported, file a bug. You need to mention the symbol codes of the console key for your keyboard layout. These can be taken from [this codepage](http://en.wikipedia.org/wiki/ISO/IEC_8859-1#Codepage_layout). We need the codes (the bold ones) for the symbol you get when pressing that key, once without and once with shift.

### How do I enable the OpenAL EFX sound effects?
Just enable `EAX 4.0 HD` in the system options.