# The relationship  of c language and assembly language function call 

## 1.Assembly language function call 

In the X86 structure, the cs register and the rip register jointly control the next instruction to be executed by the CPU (currently, the control method is different in different modes, such as: real address 2 mode and protected mode, long mode, etc.), generally in accordance with the instruction The sequence stored in the memory is executed in sequence. If you want to jump to a certain instruction in the execution of ordinary programs (excluding system calls and interrupts), you need to use `JMP`, `CALL`, `RET` and their variant instructions.

- The jmp instruction is an unconditional jump instruction, which directly jumps to a certain instruction.
- When the call instruction is executed, it will first push the address of the next instruction onto the stack, and then jump to the target instruction.
- When the ret instruction is executed, the address of the target instruction will be popped from the top of the current stack, and then jump to the target instruction.

Using the above-mentioned related instructions to match, it is possible to jump to another piece of assembly code (b) during execution of a piece of assembly code (a), and return to the next instruction of (a) after executing (b) to continue execution; Can realize function call and return. 

## 2.C language function call 

By analyzing c language compilation -> disassembled assembly code, we can see the calling method of c language. **Note that the calling mechanism of different compilation environments may be different**. The experimental environment is **gcc 4.4.7** 

#### 1.Test code 

```c
int add(int a,int b){
    int c = a+b;
    return c;
}

void main(){
    int i = 0;
    int j = 1;
    add(i,j);
}
```

#### 2.Assembly code after disassembly 

The growth direction of the stack is from high address to low address, that is, when the stack is pushed (pop), the rsp register will decrease; when the stack is popped (push), the rsp register will increase. 

leaveq` is equivalent to `movq %rbp, %rsp; popq %rbp; the main purpose of this instruction is to correspond to push %rbp; mov %rsp, %rbp at the entry of the function. 

```asm
000000000000009a <add>: ;add函数机器码和对应的汇编代码（64位）
; 地址   机器码                   汇编代码
  9a:	55                   	push   %rbp
  9b:	48 89 e5             	mov    %rsp,%rbp
  9e:	89 7d ec             	mov    %edi,-0x14(%rbp)
  a1:	89 75 e8             	mov    %esi,-0x18(%rbp)
  a4:	8b 45 e8             	mov    -0x18(%rbp),%eax
  a7:	8b 55 ec             	mov    -0x14(%rbp),%edx
  aa:	8d 04 02             	lea    (%rdx,%rax,1),%eax
  ad:	89 45 fc             	mov    %eax,-0x4(%rbp)
  b0:	8b 45 fc             	mov    -0x4(%rbp),%eax
  b3:	c9                   	leaveq 
  b4:	c3                   	retq   

00000000000000b5 <main>: ;main函数机器码和对应的汇编代码（64位）
; 地址   机器码                   汇编代码
  b5:	55                   	push   %rbp
  b6:	48 89 e5             	mov    %rsp,%rbp
  b9:	48 83 ec 10          	sub    $0x10,%rsp
  bd:	c7 45 f8 00 00 00 00 	movl   $0x0,-0x8(%rbp)
  c4:	c7 45 fc 01 00 00 00 	movl   $0x1,-0x4(%rbp)
  cb:	8b 55 fc             	mov    -0x4(%rbp),%edx
  ce:	8b 45 f8             	mov    -0x8(%rbp),%eax
  d1:	89 d6                	mov    %edx,%esi
  d3:	89 c7                	mov    %eax,%edi
  d5:	48 b8 9a 00 00 00 00 	mov    $0x9a,%rax
  dc:	00 00 00 
  df:	ff d0                	callq  *%rax
  e1:	89 45 f8             	mov    %eax,-0x8(%rbp)
  e4:	c9                   	leaveq 
  e5:	c3                   	retq   
```

Analyze the assembly code after the above disassembly. The entry code and exit code of the main function and the add function are: 

```asm
;函数入口
push %rbp   ;保存rbp的值
mov %rsp,%rbp ;将当前栈顶数值(a)->rbp寄存器
;函数出口
;以下2条汇编代码等同于leaveq
mov %rbp,%rsp ;将rbp寄存器的数值(a)->rsp,现在栈顶的数就是入口保存的rbp值
popq %rbp ;将栈顶值恢复到rbp寄存器
```

It can be concluded that the entry and exit parts of all c language functions will save and restore the value of rbp, and after saving the old value of rbp to the top of the current stack, the current stack top will be assigned to rbp; reading the assembly code of the middle part of the function, it is found not The value of rbp will be changed. In this case, no matter how the middle part of the function changes the value of rsp (maybe the function will use push or pop instructions, or use call instructions to push the stack, etc., instructions that can change the value of the rsp register), and finally You can restore the stack environment to the stack environment at the time of entry when the function exits (the stack environment refers to the value of the rsp and rbp registers, as well as the value in the stack). 

The middle part of the add function: 

```asm
mov    %edi,-0x14(%rbp) ;保存第一个参数的值
mov    %esi,-0x18(%rbp) ;保存第二个参数的值
mov    -0x18(%rbp),%eax
mov    -0x14(%rbp),%edx
lea    (%rdx,%rax,1),%eax
mov    %eax,-0x4(%rbp) ;保存局部变量c的值
mov    -0x4(%rbp),%eax ;保存返回值到eax
```

First, rbp is given a new value (the top of the current stack) at the end of the entry part, and secondly, because the stack is expanded from high address to low address; so the above code is equivalent to first saving the values of edi and esi to a certain direction of memory stack expansion. 2 locations (rbp-0x14, rbp-0x18), then read these two values in the memory to perform operations, and save them to another location in the memory stack expansion direction (rbp-0x4); compare the add function In the c language code, you can find the memory (rbp-0x14, rbp-0x18) location and finally save the 2 input parameters of the function, the memory (rbp-0x4) location, and finally save the local variable c; from this, the register edi, esi passes in two parameters for add, and the register eax saves the return parameters. 

Observe the middle part of the main function to verify the above hypothesis: 

```asm
sub    $0x10,%rsp 		;rsp=rsp-0x10 使得在callq调用时，将下一条指令地址保存到(rsp-0x10)位置
movl   $0x0,-0x8(%rbp)	;保存第一个局部变量i的值0
movl   $0x1,-0x4(%rbp)	;保存第二个局部变量j的值1
mov    -0x4(%rbp),%edx	
mov    -0x8(%rbp),%eax	
mov    %edx,%esi		;将j的值保存到esi中（第二个参数）
mov    %eax,%edi		;将i的值保存到edi中（第一个参数）
mov    $0x9a,%rax       ;将add函数的入口地址保存到rax中

callq  *%rax            ;调用add函数（将下一条指令地址压栈，然后跳转到0x9a处执行，即跳到add函数执行第一条指令）
mov    %eax,-0x8(%rbp)  ;将返回值赋值给i，（rbp-0x8）位置代表变量i
```

When the add function and the mian function return, the following instructions are used: 

```asm
retq 
```

When the instruction is 64-bit, it is a variant of the ret instruction. Because when the instruction is executed, the exit part of the called function has been executed, and the stack is restored to the environment when the caller just entered. The callee's execution of the ret instruction will pop up the instruction address at the top of the stack pointed to by the current rsp, and then jump To the instruction execution. Therefore, when function a calls function b, make sure that when jumping to the entry of b, the top of the stack pointed to by the current rsp saves the instruction address that function a wants to point to after function b returns. The return value is stored in the register eax. 

#### 3.Summary

If you link the callq instruction of the caller's mian function with the retq instruction of the callee's add function, as follows:

```asm
00000000000000b5 <main>: ;main函数机器码和对应的汇编代码（64位）
; 地址   机器码                   汇编代码
  b9:	48 83 ec 10          	sub    $0x10,%rsp  ;将rsp栈指针赋予新值newRsp，相当于初始化了一个新栈newStack
  ;...........
  d5:	48 b8 9a 00 00 00 00 	mov    $0x9a,%rax
  dc:	00 00 00  
  df:	ff d0                	callq  *%rax	   ;将mian函数下一条指令地址（0xel）压到新栈newStack，然后跳转到（0x9a）执行
  e1:	89 45 f8             	mov    %eax,-0x8(%rbp)	
  ;...........
  e4:	c9                   	leaveq             ;mian函数执行完成后，恢复到main函数入口时的栈环境，同时销毁了newStack（rsp = rbp）
  ;...........   
000000000000009a <add>: ;add函数机器码和对应的汇编代码（64位）
; 地址   机器码                   汇编代码
  9a:	55                   	push   %rbp        ;将mian函数的rbp保存到新栈newStack
  9b:	48 89 e5             	mov    %rsp,%rbp   ;让rbp指向新栈newStack栈顶
  ;........................
  b3:	c9                   	leaveq             ;add业务代码执行完成，恢复到入口时的新栈newStack环境，此时新栈newStack中只保存了（0xel），即main下一条指令地址
  b4:	c3                   	retq               ;弹出0xel,并跳转到（0xel）执行，，此时新栈newStack无数据，但是rsp仍然等于newRsp，即栈还未销毁。
```

[![cxmYSU.gif](https://z3.ax1x.com/2021/04/25/cxmYSU.gif)](https://imgtu.com/i/cxmYSU)

Through the combination of rbp and rsp, at the entry of the function, two instructions are used, and a stack structure is used for each function to save the local variables defined in the function or the input parameters of the function. After the entry is executed, rbp represents the stack of the current function. At the end, push (rbp-x) to the stack; when the function exits, the stack environment is restored to the stack environment when the function was just jumped to (the first code of the function has not been executed). That is, when function b is called, a new stack environment is generated to save the parameters and local variables of the function. When function b returns after execution, the stack environment will be restored to before the call, so as not to affect the correct execution of the original function . 

Use registers as the method of passing function parameters. The function caller places the first 6 integer parameters in the general registers RDI, RSI, RDX, RCX, R8 and R9 in order from left to right; at the same time, registers XMM0~XMM7 are used to store floating-point variables, while RAX Registers are used to save the return value of the function. All the parameters of the function and local variables will be saved to the stack of the function. Therefore, after the parameters are saved to the stack, these registers can be used at will, because for variables and parameters The assignment of will be done directly through the stack. 

## 3.Reference 

[AMD64 Architecture Programmer’s Manual, Volume 1: Application Programming](https://www.amd.com/system/files/TechDocs/24592.pdf)

[一个64位操作系统的设计与实现 第 2 章　环境搭建及基础知识](https://www.ituring.com.cn/book/2450)