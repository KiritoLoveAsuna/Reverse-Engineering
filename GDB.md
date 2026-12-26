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
x/20i $pc       # show next 20 instructions
x/1xb $rdx+$rax # examine 1 byte in hex at address rdx + rax
info registers  # show registers
x/32gx $sp      # inspect stack
x/s $x0         # treat x0 as string pointer
p/x $eax        # print the value of EAX in hexadecimal
p/c $al         # print the value of AL as a character     
set disassemble-next-line on   # Tells GDB to automatically show the next instruction around the program counter when execution stops. Useful when single-stepping assembly.
display/i $pc                  # Automatically prints the instruction at the current program counter every time the program stops.
set pagination off             # Disables GDB’s “press Enter to continue” paging.
set disassembly-flavor intel(att)   # display assembly in Intel syntax instead of the default AT&T syntax
b address/function_name   # set breakpoints
- b *_start+10, b *0x40100a
r               # run the program
c               # continue to next breakpoint
```
