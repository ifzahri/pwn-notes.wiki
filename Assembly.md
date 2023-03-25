# Assembly

Assembly code is the code that actually runs on your computer by the processor. For instance take some C code:
```void.c
#include <stdio.h>

void main(void)
{
    puts("Hello World!");
}
```

After creating the program, it doesn't necessarily run directly using that code. The purpose of languages like C, is that we can program without having to really deal with assembly code. We write code that is handed to a compiler, and the compiler takes that code and generates assembly code that will accomplish whatever the C code tells it to. Then the assembly code is what is actually ran on the processor. After the code get compiled, it should look like this.

```main.asm
0000000000001135 <main>:
    1135:       55                      push   rbp
    1136:       48 89 e5                mov    rbp,rsp
    1139:       48 8d 3d c4 0e 00 00    lea    rdi,[rip+0xec4]        # 2004 <_IO_stdin_used+0x4>
    1140:       e8 eb fe ff ff          call   1030 <puts@plt>
    1145:       90                      nop
    1146:       5d                      pop    rbp
    1147:       c3                      ret    
    1148:       0f 1f 84 00 00 00 00    nop    DWORD PTR [rax+rax*1+0x0]
    114f:       00
```

Also with assembly code, there is a lot of different architectures. Different types of processors can run different types of assembly code architectures. The two we are dealing with the most here will be 64 bit, and 32 bit ELF (Executable and Linkable Format). I will often call these two things `x64` and `x86`

In order to build a working and useful programs in assembly, the programmer need to use linux system calls that provided by the kernel. This system calls is usually built into operating system as default, to provide funstions to be able to reading input and writing output. [Click here to view an example of a Linux System Call Table and its corresponding OPCODES (Operation Codes).](https://chromium.googlesource.com/chromiumos/docs/+/HEAD/constants/syscalls.md#x86-32_bit)

To write a program in assembly, firstly we create a variable 'msg' in our .data section and assign it the string we want to output in this case 'Hello, world!'. In our .text section we tell the kernel where to begin execution by providing it with a global label _start: to denote the programs entry point.

We will be using the system call sys_write to output our message to the console window. This function is assigned OPCODE 4 in the Linux System Call Table. The function also takes 3 arguments which are sequentially loaded into EDX, ECX and EBX before requesting a software interrupt which will perform the task.

The arguments passed are as follows:

* EDX will be loaded with the length (in bytes) of the string.
* ECX will be loaded with the address of our variable created in the .data section.
* EBX will be loaded with the file we want to write to – in this case STDOUT.

The datatype and meaning of the arguments passed can be found in the function's definition. We compile, link and run the program using the commands below.

```hello.asm
SECTION .data 
msg    db  'hello world!', 0Ah      ; we should to count character of this letter
                                    ; we assume 1 bytes/char and he has 13 bytes

SECTION .text
global  _start                      ; there is entry point and must be named as
                                    ; _start if you want to use different entry
                                    ; point we should specify at ld command with -e 
                                    ; ld -e <entry_point> -o out input.o

_start:
    
    mov     edx, 13                 ; number of bytes of strings
    mov     ecx, msg                ; move the memory address to our message 
    mov     ebx, 1                  ; write the STDOUT file
    mov     eax, 4                  ; invoke SYS_WRITE (kernel opcode 4)
    int     80h

    mov     ebx, 0
    mov     eax, 1
    int     80h
```

```
$ nasm -f elf hello.asm
$ ld -m elf_i386 -o hello hello.o 
$ ./hello
hello world!
Segmentation fault
```
Adter the program ran, we got a segmentation fault, it's because computer programs can be thought of as a long strip of instructions that are loaded into memory and divided up into sections (or segments). This general pool of memory is shared between all programs and can be used to store variables, instructions, other programs or anything really. Each segment is given an address so that information stored in that section can be found later.

To execute a program that loaded, we can use `global label _start`, this label is used to tell the operating system, which memory in program that can be found and executed. The memory is accessed following the program logic (sequentially). It's important for the program to add where to begin and where to end the execution. The result is the program continued to executing sequentially, the next address. It caused the program to choke and terminate the process instead leaving us the error message that says 'Segmentation Fault', to prevent this, we can call `sys_exit` at the end of programs to tell the program when the process is terminated and return the memory back to general pool.

`sys_exit` has a simple function definition. In the Linux System Call Table it is allocated OPCODE 1 and is passed a single argument through `EBX`.

In order to execute this function all we need to do is:

* Load `EBX` with 0 to pass zero to the function meaning 'zero errors'.
* Load `EAX` with 1 to call `sys_exit`.
* Then request an interrupt on libc using INT 80h.
* We then compile, link and run it again.

```helloworld.asm
SECTION .data
msg     db      'Hello World!', 0Ah
 
SECTION .text
global  _start
 
_start:
 
    mov     edx, 13
    mov     ecx, msg
    mov     ebx, 1
    mov     eax, 4
    int     80h
 
    mov     ebx, 0      ; return 0 status on exit - 'No Errors'
    mov     eax, 1      ; invoke SYS_EXIT (kernel opcode 1)
    int     80h
```

```
$ nasm -f elf helloworld.asm
$ ld -m elf_i386 helloworld.o -o helloworld
$ ./helloworld
Hello World!
```