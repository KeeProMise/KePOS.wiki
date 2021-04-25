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

When changing the input parameters of the add function to a float variable and an int variable:

```c
int add(float a,int b){

    int c = a+b;

    return c;

}
```

View the disassembled assembly code:

```asm
0000000000000027 <add>:
  27:	55                   	push   %rbp
  28:	48 89 e5             	mov    %rsp,%rbp
  2b:	f3 0f 11 45 ec       	movss  %xmm0,-0x14(%rbp)
  30:	89 7d e8             	mov    %edi,-0x18(%rbp)
  33:	f3 0f 2a 45 e8       	cvtsi2ssl -0x18(%rbp),%xmm0
  38:	f3 0f 58 45 ec       	addss  -0x14(%rbp),%xmm0
  3d:	f3 0f 2c c0          	cvttss2si %xmm0,%eax
  41:	89 45 fc             	mov    %eax,-0x4(%rbp)
  44:	8b 45 fc             	mov    -0x4(%rbp),%eax
  47:	c9                   	leaveq 
  48:	c3                   	retq   
```

It can be found that the function will get the input float parameter from the xmm0 register.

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
  b9:	48 83 ec 10          	sub    $0x10,%rsp  ;将rsp栈指针赋予新值newRsp，相当于初始化了一个空栈newStack
  ;...........
  d5:	48 b8 9a 00 00 00 00 	mov    $0x9a,%rax
  dc:	00 00 00  
  df:	ff d0                	callq  *%rax	   ;将mian函数下一条指令地址（0xel）压到栈newStack，然后跳转到（0x9a）执行
  e1:	89 45 f8             	mov    %eax,-0x8(%rbp)	;add函数retq执行后，跳回到该指令继续执行main函数。
  ;...........
  e4:	c9                   	leaveq             ;mian函数执行完成后，恢复到main函数入口时的栈环境，同时销毁了newStack（rsp = rbp）
  ;...........   
000000000000009a <add>: ;add函数机器码和对应的汇编代码（64位）
; 地址   机器码                   汇编代码
  9a:	55                   	push   %rbp        ;将mian函数的rbp保存到新栈newStack
  9b:	48 89 e5             	mov    %rsp,%rbp   ;让rbp指向新栈newStack栈顶
  ;........................
  b3:	c9                   	leaveq             ;add业务代码执行完成，恢复到入口时的新栈newStack环境，此时新栈newStack中只保存了（0xel），即main下一条指令地址
  b4:	c3                   	retq               ;弹出0xel,并跳转到（0xel）执行，此时rsp=newRsp，恢复栈环境到mian函数未执行Call时。
```

[![cxmYSU.gif](https://z3.ax1x.com/2021/04/25/cxmYSU.gif)](https://imgtu.com/i/cxmYSU)

When a **C language function X** is executed, **before the first instruction** of the function **X** is executed, a **stack** will be initialized, **(rsp minus the address of a stack unit)**  is the **stack base address** of the current function **X**—one stack unit is subtracted, because when function X exits (ret), an additional stack unit number will be popped from the stack as the return address, because ret The instruction is also executed in the current function X, so the stack base address of function X should be **(rsp minus the address of a stack unit) before the first instruction executed by function X**.

**The bottom of the stack** saves the return address of the **function** (that is, after the execution of function X, which address should be returned to execute the instruction) and the rbp value at the entry of function X, and then save function X will use it **Local variables and function parameters**. The function caller places the first 6 integer parameters in the general registers RDI, RSI, RDX, RCX, R8 and R9 in order from left to right; at the same time, registers XMM0~XMM7 are used to store floating-point variables, while RAX Registers are used to save the return value of the function. All the parameters and local variables of the function will be saved to the stack of the function. Therefore, after the parameters are saved to the stack, these registers can be used at will, because The assignment of variables and parameters will be done directly through the **stack**.

When **function X ends** and returns, current rsp will point to the stack base address of function X.

## 3.Reference 

[AMD64 Architecture Programmer’s Manual, Volume 1: Application Programming](https://www.amd.com/system/files/TechDocs/24592.pdf)

[一个64位操作系统的设计与实现 第 2 章　环境搭建及基础知识](https://www.ituring.com.cn/book/2450)