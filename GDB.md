# GDB
```
set architecture aarch.64
set architecture i386:x86-64
```
### Plugin
GEF
```
wget -O ~/.gdbinit-gef.py -q https://gef.blah.cat/py
echo source ~/.gdbinit-gef.py >> ~/.gdbinit
```
# GDB-Multiarch
Preparation
```
set architecture xxxx
target remote 127.0.0.1:1234
set disassemble-next-line on   # Tells GDB to automatically show the next instruction around the program counter when execution stops. Useful when single-stepping assembly.
set pagination off             # Disables GDB’s “press Enter to continue” paging.
```
### Find entry point
```
readelf -h ./nightfall_loader | grep 'Entry point'
```
### instructions
```
si              # step one instruction
ni              # next instruction, step over calls
x/32gx $sp      # inspect stack
x/FMT ADDRESS
p/x $eax        # print the value of EAX in hexadecimal
p/c $al         # print the value of AL as a character     
set disassemble-next-line on   # Tells GDB to automatically show the next instruction around the program counter when execution stops. Useful when single-stepping assembly.
display/i $pc                  # Automatically prints the instruction at the current program counter every time the program stops.
set pagination off             # Disables GDB’s “press Enter to continue” paging.
set disassembly-flavor intel(att)   # display assembly in Intel syntax instead of the default AT&T syntax
b address/function_name   # set breakpoints
info registers  # show registers
- b *_start+10, b *0x40100a
r               # run the program
c               # continue to next breakpoint
```
FMT Format
| | | |
| :--- | :--- | :--- |
| **Count** | The number of times we want to repeat the examine | `2, 3, 10` |
| **Format** | The format we want the result to be represented in | `x(hex), s(string), i(instruction)` |
| **Size** | The size of memory we want to examine | `b(byte), h(halfword), w(word), g(giant, 8 bytes)` |
