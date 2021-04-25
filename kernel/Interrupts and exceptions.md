# Interrupts and exceptions 

## 1.Introduction 

KePOS runs in the long mode. In the long mode, the interrupt and exception handling process is as follows:

1. The cpu will **automatically** find the current interrupt and exception descriptors from the interrupt description IDT table according to the interrupt/exception vector, and then select the corresponding stack pointer from the Tss table according to the IST in the descriptor. Assign to RSP to complete the stack switch; then, the cpu will automatically save the rsp, ss, cs, and rip register values to the new stack. In the long mode, regardless of whether the CPL conversion occurs, the rip, rsp when the interrupt/exception occurs will be changed. , Ss, cs are pushed on the stack, and if there is an error code in the exception, the error code will be automatically pushed on the stack. After execution, the stack environment is as follows: 

[![cz1X60.png](https://z3.ax1x.com/2021/04/25/cz1X60.png)](https://imgtu.com/i/cz1X60)



2. Then assign the segment selector and function linear address in the interrupt descriptor of the interrupt/exception in the IDT table to the cs and rip registers, find the interrupt/exception handler, and execute it. After execution, you can use the **iretq** instruction to pop up the rsp, rip, cs, and ss saved in the interrupt stack to complete the interrupt return, as shown in the figure: 

[![czloGR.png](https://z3.ax1x.com/2021/04/25/czloGR.png)](https://imgtu.com/i/czloGR)

## 2.Implement

#### 1.Set up IDT table

Through the above description, to complete the interrupt/exception correctly, the interrupt descriptor of the interrupt/exception must be initialized in the IDT table according to the interrupt/exception vector.

The following function completes the function of setting the interrupt descriptor. 

```c
//参数n 表示中断/异常的向量
//参数ist 表示设置的中断栈编号
//参数attribute 表示该描述符的其他属性
//codeAddress 表示该中断/异常的处理程序所在的线性地址
void setIDTItem(unsigned long n,unsigned long ist,unsigned long attribute,unsigned long codeAddress){
    unsigned long * descriptAddr = (unsigned long *)(IDTbase+(n<<4));
    unsigned long low;
    unsigned long high;
    high = codeAddress >> 32;
    low = (0x08) << 16;
    low += (ist << 32);
    low += (attribute << 40);
    low += ((codeAddress >> 16) << 48);
    low += (codeAddress & ((1UL << 16)-1));
    (* descriptAddr) = low;
    (* (descriptAddr+1)) = high;
}
```

#### 2.Set up the TSS table

To complete the stack switch correctly, you also need to set the TSS table. The following function is used to set the TSS table. 
```c
//设置TSS结构数据
void setTss64(unsigned long rsp0,unsigned long rsp1,unsigned long rsp2,unsigned long ist1,unsigned long ist2,unsigned long ist3,unsigned long ist4,unsigned long ist5,unsigned long ist6,unsigned long ist7)
{
    *(unsigned long *)(TSS64base+4) = rsp0;
    *(unsigned long *)(TSS64base+12) = rsp1;
    *(unsigned long *)(TSS64base+20) = rsp2;

    *(unsigned long *)(TSS64base+36) = ist1;
    *(unsigned long *)(TSS64base+44) = ist2;
    *(unsigned long *)(TSS64base+52) = ist3;
    *(unsigned long *)(TSS64base+60) = ist4;
    *(unsigned long *)(TSS64base+68) = ist5;
    *(unsigned long *)(TSS64base+76) = ist6;
    *(unsigned long *)(TSS64base+84) = ist7;
}

//调用上面的函数设置TSS为：
setTss64(0xffff8000001fffff, 0xffff8000001fffff, 0xffff8000001fffff, 0xffff8000001fefff,0xffff8000001fdfff, 0xffff8000001fdfff, 0xffff8000001fdfff, 0xffff8000001fdfff, 0xffff8000001fdfff, 0xffff8000001fdfff);
```

#### 3.Design interrupt/exception handler 

At the entrance of the interrupt/exception handler, we need to protect the scene. First, the cpu will automatically save rsp, rip, cs, and ss. Therefore, at the entrance of the interrupt/exception program, we also need to save the value of the general-purpose register. When the interrupt/exception function executes the **Iretq** instruction to exit to the program before the interrupt, the scene must be restored first. 

```c
//保护现场，中断/异常处理程序的入口。
#define protectRegsiter  \
    "cld         \n\t"         \
    "cli            \n\t"          \
   "pushq %rax      \n\t"     \     
   "pushq %rax      \n\t"     \
   "movq  %es,   %rax   \n\t"     \
   "pushq %rax      \n\t"     \
   "movq  %ds,   %rax   \n\t"     \
   "pushq %rax      \n\t"     \
   "xorq  %rax,  %rax   \n\t"     \
   "pushq %rbp      \n\t"     \
   "pushq %rdi      \n\t"     \
   "pushq %rsi      \n\t"     \
   "pushq %rdx      \n\t"     \
   "pushq %rcx      \n\t"     \
   "pushq %rbx      \n\t"     \
   "pushq %r8       \n\t"     \
   "pushq %r9       \n\t"     \
   "pushq %r10      \n\t"     \
   "pushq %r11      \n\t"     \
   "pushq %r12      \n\t"     \
   "pushq %r13      \n\t"     \
   "pushq %r14      \n\t"     \
   "pushq %r15      \n\t"     \
   "movq  $0x10, %rdx   \n\t"     \
   "movq  %rdx,  %ds    \n\t"     \
   "movq  %rdx,  %es    \n\t"
//恢复现场并返回
extern void backRegsiter();
__asm__ (
"backRegsiter: \n\t"
"popq  %r15 \n\t"
"popq  %r14 \n\t"
"popq  %r13 \n\t"
"popq  %r12 \n\t"
"popq  %r11 \n\t"
"popq  %r10 \n\t"
"popq  %r9 \n\t"
"popq  %r8 \n\t"
"popq  %rbx \n\t"
"popq  %rcx \n\t"
"popq  %rdx \n\t"
"popq  %rsi \n\t"
"popq  %rdi \n\t"
"popq  %rbp \n\t"
"popq  %rax \n\t"
"movq  %rax,  %ds \n\t"
"popq  %rax \n\t"
"movq  %rax,  %es \n\t"
"popq  %rax \n\t"
"addq  $0x10, %rsp \n\t"
"sti                \n\t"
"iretq \n\t"          ;调用iretq返回中断前程序。
);
```

In order to save the scene code and restore the scene code, the universality when there is an error code and an error-free interrupt/exception occurs, two function macros are designed: 

```c
//无错误码的异常入口程序
#define noErrorCodeTrapInit(errorVector)    \
extern void funTrap(errorVector) ;\
__asm__ (  "fun"#errorVector"call: \n\t"   \
            "pushq $0              \n\t"   \       //无错误码时，会自动在保存通用寄存器时，压入一个值0
            protectRegsiter  \
            "movq %rsp , %rdi  \n\t"                                  \
            "leaq backRegsiter(%rip) , %rax \n\t"\
            "pushq %rax \n\t"                    \
            "movq $"#errorVector", %rsi \n\t" \
            "jmp doError \n\t"\
);

//有错误码的异常入口程序
#define ErrorCodeTrapInit(errorVector)    \
extern void funTrap(errorVector) ;\
__asm__ (  "fun"#errorVector"call: \n\t"   \
            protectRegsiter  \
            "movq %rsp , %rdi  \n\t"                                  \
            "leaq backRegsiter(%rip) , %rax \n\t"\
            "pushq %rax \n\t"                    \
            "movq $"#errorVector", %rsi \n\t" \
            "jmp doError \n\t"\
);
```

The above 2 functions first save the scene, and then save the current rsp and error code to rdi and rsi according to the rules of c language parameter transfer, as the input parameters of the c language function to be called. Before jumping to the c language function doError, push the first address of the function at the recovery site into the bottom of the doError function stack. After the execution of doError is over, you can jump to the backRegsiter to execute the recovery site through the retq instruction.

Regardless of the vector number, the interrupt/exception will eventually call doError to handle: 

```c
//中断/异常真正的业务处理函数
void doError(unsigned long rsp,unsigned long errorVector){
    if(errorVector == 0) doDivideError(rsp);
    else if (errorVector == 1) doDebug(rsp);
    else if (errorVector == 2) doNmi(rsp);
    else if (errorVector == 3) doInt3(rsp);
    else if (errorVector == 4) doOverflow(rsp);
    else if (errorVector == 5) doBounds(rsp);
    else if (errorVector == 6) doUndefinedOpcode(rsp);
    else if (errorVector == 7) doDevNotaAvailable(rsp);
    else if (errorVector == 8) doDoubleFault(rsp);
    else if (errorVector == 9) doCoprocessorSegmentOverrun(rsp);
    else if (errorVector == 10)doInvalidTSS(rsp);
    else if (errorVector == 11) doSegmentNotPresent(rsp);
    else if (errorVector == 12) doStackSegmentFault(rsp);
    else if (errorVector == 13) doGeneralProtection(rsp);
    else if (errorVector == 14) doPageFault(rsp);

    else if (errorVector == 16) doX87FPUError(rsp);
    else if (errorVector == 17) doAlignmentCheck(rsp);
    else if (errorVector == 18) doMachineCheck(rsp);
    else if (errorVector == 19) doSIMDException(rsp);
    else if (errorVector == 20) doVirtualizationException(rsp);
    else if (errorVector >=32)  doInterrupt(rsp,errorVector);  //如果向量号》=32，表明是中断程序。
    else {
        color_printk(RED,BLACK,"undefined Error Vector:%#018lx\n",errorVector);
        while(True);
    }
}
//中断业务处理程序
void doInterrupt(unsigned long rsp,unsigned long vector){
      if(vector == 0x20) timeHandle(rsp);
      else if(vector == 0x21) keyboardHandle(rsp);
      else if(vector == 0x2c) mouseHandle(rsp);
      
      else{
          unsigned long * rip = NULL;
          rip = (unsigned long *)(rsp + RIP);
          color_printk(RED,BLACK,"do_IRQ:%#02lx\t",vector);
          color_printk(RED,BLACK,"<RIP:%#018lx\tRSP:%#018lx>\n",*rip,rsp);
      }

      io_out8(0x20,0x20);
      io_out8(0xa0,0x20);
}
```

#### 4.Expand 

If you want to extend the interrupt/exception function, you can directly modify the doError program or the doInterrupt program to complete it. 

## 3.Reference

[AMD64 Architecture Programmer’s Manual, Volume 2: System Programming](https://www.amd.com/system/files/TechDocs/24593.pdf)

[第 6 章　处理器体系结构-第6章](https://www.ituring.com.cn/book/tupubarticle/26329)

[项目代码github](https://github.com/KeeProMise/KePOS)