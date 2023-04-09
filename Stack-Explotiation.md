# Stack Exploitation

Binary Exploitation is about finding vulnerabilities in programs and utilising them to do what you wish. Sometimes this can result in an authentication bypass or the leaking of classified information, but occasionally (if you're lucky) it can also result in Remote Code Execution (RCE). The most basic forms of binary exploitation occur on the stack, a region of memory that stores temporary variables created by functions in code.
When a new function is called, a memory address in the calling function is pushed to the stack - this way, the program knows where to return to once the called function finishes execution. 

Let's take a look at the example. The example consists of two files, `main.c` and `vuln`, which is an `ELF` file. The tools that going to be used in this is Radare2

To start the analysis, use the syntaxes
```
$ r2 -d -A vuln
```
`-d` is used to run the program, and `-A` is used to performs the analysis. We can also disassemble the function (in this case, `main`) with 
```
s main; pdf
```
`s main` stands for seek to function (`main`), while `pdf` is stands for Print Disassembly Function (print the disassemble output). The result is below:
```
0x080491ab      55             push ebp
0x080491ac      89e5           mov ebp, esp
0x080491ae      83e4f0         and esp, 0xfffffff0
0x080491b1      e80d000000     call sym.__x86.get_pc_thunk.ax
0x080491b6      054a2e0000     add eax, 0x2e4a
0x080491bb      e8b2ffffff     call sym.unsafe
0x080491c0      90             nop
0x080491c1      c9             leave
0x080491c2      c3             ret
```
The call for `unsafe` function is at `0x080491bb`, and we can put a breakpoint there. Breakpoint is simply a point that we put, to intentionally pauses the program for the user to run the other commands. To do that, we can put `db <function location>` and use `dc` to continue the running file to carry on the program. The breakpoint is designed to break before the `unsafe` function is called.

The top of the stack can be analyzed
```
[0x08049172]> pxw @ esp
0xff984af0 0xf7efe000         [...]
```
`0xff984af0` is the position, while `0xf7efe000` is the value. For continue the operation step-by-step, we can move by the instruction using `ds` and check the stack again.
```
[0x08049172]> pxw @ esp
0xff984aec  0x080491c0 0xf7efe000
```
Huh, something's been pushed onto the stack - the value `0x080491c0`. This looks like it's in the binary - but where?

