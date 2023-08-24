Flag: Mak1ng_shelLcodE_i5_veRy_eaSy

Writing a shellcode is quite fun. The .s contains the assembly code to compile it we need to: nsam shellcode.s -o raw_shell_code After that we need to read the data: hexdump -e '16/1 "\\x%02x"' raw_shell_code then copy the data to a buffer in a python program and run!
Good to remeber:

nasm -f elf64 test1.s -o test1.o; ld test1.o -o test1; ./test1

nasm -f elf32 test1.s -o test1.o; ld test1.o -o test1; ./test1

**[Link to Files](https://github.com/tomerbasin/Pwnable/tree/master/asm)**

In order to enter the name of the file, I made a little script, it is also included

![image](https://github.com/tomerbasin/Pwnable/assets/57170131/bdebcc7c-b3b2-425c-99d4-6740498adcb3)
