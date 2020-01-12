# DanOS Documentation
### This wiki page serves as a documentation for the assembly code.  
_The source code for `os.asm` contains comments on every single line which may serve as a better documentation than this. Note that x86 assembly uses the C calling convention. All numeric values in this source code use hexadecimal (denoted by a number followed by the letter `h` with no spaces in between) unless otherwise specified (b = binary, d = decimal, etc)._  

Any text followed by a semicolon `;` is regarded as a comment line by the assembler.
Any text followed by the comment keyword `COMMENT` is regarded as a comment block by the assembler (delimited by 2 characters).  
***
The directives used in this source code includes the following:  
* `.386` This is to compile for a 80386 CPU  
* `option segment:use16` This is to force 16-bit segments instead of the default 32-bits
* `.model tiny` This uses a tiny memory model
* `.code` Anything below this is where the code starts. Everything before this should only be directives
* `org <hex_address>` This is the entry point for the bootloader
* `END <main>` To end the main subroutine and mark the end of file
***
The following are instructions used throughout the entire source code  
* `jmp` Jumps to a certain label or subroutine
* `nop` "No operation for one CPU cycle"
* `cli` Clears the Interrupt flag
* `add <dst_register> <value>` Adds a numeric value to the specified register
* `mov <dst_register> <src_register>` Moves the value from the source to the destination register
* `CALL <subroutine>` Calls the subroutine
* `lodsb` This is equivalent to a For loop in C: it increments to the next byte and places values into register `al`
* `jz <subroutine>` Branches to the subroutine if the zero flag is set or true
* `cmp <dst_register> <value>` Compares the two values together. This is used in conjunction with a branch condition like `jz`
* `je <subroutine>` Branches to the subroutine if the equal flag is set or true
* `int <value>` Initialize the specified interrupt
* `RET` Return the callee to the caller and continue the code. Works exactly like return in C/C++
* `stodb` Stores a-low at address ES and post increment by 1 byte
* `repe cmpsb` Compares the di register with the register specified on the previous line, usually with a `mov` instruction
* `hlt` Halts the CPU
***
Logical Operators used in the source code
* `xor` Exclusive OR operation
* `or` Normal OR operation
* `and` Normal AND operation