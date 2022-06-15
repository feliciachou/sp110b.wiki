### malloc
Memory allocation (malloc), is an in-built function in C. This function is used to assign a specified amount of memory for an array to be created. It also returns a pointer to the space allocated in memory using this function.

### The need for malloc
In the world of programming where every space counts, there are numerous times when we only want an array to have a specific amount of space at run time. That is, we want to create an array occupying a particular amount of space, dynamically. We do this using malloc.

### Syntax
We know what malloc returns and we know what it requires as an input, but how does the syntax of the function work. The illustration below shows that:
![image](https://user-images.githubusercontent.com/79677946/173941279-13a85f26-5322-4625-9d6f-aa8738646f30.png)


Example : 
```
#include<stdio.h>
#include <stdlib.h> 
int main() {

    int* ptr1;
    // We want ptr1 to store the space of 3 integers
    ptr1 = (int*) malloc (3 * sizeof(int));

    if(ptr1==NULL){
      printf("Memory not allocated. \n");
    }
    else{printf("Memory allocated succesfully. \n");
    // This statement shows where memory is allocated
    printf("The address of the pointer is:%u\n ", ptr1);
    
    // Here we assign values to the ptr1 created
    for(int i=0;i<3;i++){
      ptr1[i] = i;
    }
    // Printing the vlaues of ptr1 to show memory allocation is done
    for(int i=0;i<3;i++){
      printf("%d\n", ptr1[i]);
    }

    }
    
}
```
![image](https://user-images.githubusercontent.com/79677946/173941349-c1d2a8ea-2812-4a6e-a0c9-f0e740e8211d.png)


# CPU0 
Cpu0 is a 32-bit architecture. It has 16 general purpose registers (R0, …, R15), co-processor registers (like Mips), and other special registers.
![Architectural block diagram of the Cpu0 processor](https://jonathan2251.github.io/lbd/_images/14.png)

General Purpose Register

| Register | Description |
| --- | --- |
| R0 |Constant register, value is 0
 |
| R1 - R10 | General-purpose registers |
| R11| Global Pointer register (GP) |
| R12 | Frame Pointer register (FP) |
| R13 | Stack Pointer register (SP) |
| R14 | Link Register (LR) |
| R15 | Status Word Register (SW) |

co-processor 0 register
| Register | Description |
| --- | --- |
| 0 | Program Counter (PC) |
| 1 | Error Program Counter (EPC) |

others register
| Register | Description |
| --- | --- |
| IR | Instruction register |
| MAR | Memory Address Register (MAR) |
| MDR | Memory Data Register (MDR) |
| HI | High part of MULT result |
| LO | Low part of MULT result |

# The Cpu0 Instruction Set
The Cpu0 instruction set can be divided into three types: L-type instructions, which are generally associated with memory operations, A-type instructions for arithmetic operations, and J-type instructions that are typically used when altering control flow (i.e. jumps). 
![Cpu0’s three instruction formats](https://jonathan2251.github.io/lbd/_images/22.png)


## GNU
### What is GNU?

The GNU operating system is a complete free software system, upward-compatible with Unix. GNU stands for “GNU's Not Unix.” It is pronounced as one syllable with a hard g.

The name "GNU" was chosen because it met a few requirements; first, it was a recursive acronym for "GNU's Not Unix," second, because it was a real word, and third, it was fun to say (or sing).

The project to develop the GNU system is called the “GNU Project.” The GNU Project was conceived in 1983 as a way of bringing back the cooperative spirit that prevailed in the computing community in earlier days—to make cooperation possible once again by removing the obstacles to cooperation imposed by the owners of proprietary software.

Every computer user needs an operating system; if there is no free operating system, then you can't even get started using a computer without resorting to proprietary software. So the first item on the free software agenda obviously had to be a free operating system .

The operating system compatible with Unix because the overall design was already proven and portable, and because compatibility makes it easy for Unix users to switch from Unix to GNU.

## macro processor
**A macro processor**
*  Essentially involve the substitution of one group of characters or lines for another.
*  Normally, it performs no analysis of the text it handles.
*  It doesn’t concern the meaning of the involved statements during macro expansion
*  The design of a macro processor generally is machine independent.
* C uses a macro preprocessor to support language extensions, such as named constants, expressions, and file inclusion.
![image](https://user-images.githubusercontent.com/79677946/173952392-a64e7cd2-e330-43dd-b056-6b88fcdf10e0.png)
![image](https://user-images.githubusercontent.com/79677946/173952854-6fe92c34-f12d-4100-adec-dfcd43f67ee9.png)

References : 
https://www.educative.io/answers/how-to-use-malloc-in-c
https://jonathan2251.github.io/lbd/llvmstructure.html#cpu0-processor-architecture-details
https://www.gnu.org/gnu/gnu-history.html
http://osnet.cs.nchu.edu.tw/powpoint/MASM_SP_962/SystemSoftware/Chapter4-1.pdf