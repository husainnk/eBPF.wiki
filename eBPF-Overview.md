eBPF stands for the extended Berkeley Packet Filter. 
- Allows users to write safe programs that get run in kernel space and have special knowledge of various kernel events.
- It models a machine with mul-tiple registers 
- It allows users to perform basic arithmetic operations like addition, subtraction, and multiplication as well as bitwise operations like bitwise-AND, bitwise-OR, and bitwise-XOR.
- Operations can occur on both 32-bit and 64-bit datatypes. eBPF supports jumps (bothconditional and unconditional)
- Recently, it has added support for loops.

## Registers

- 10 general purpose registers.
- a read-only frame pointer register.
All of them are 64-Bit Wide.

In the case of a BPF program being used as a packet filter and the program is triggered through an incoming packet, the program will be executed and the registers R1 and R10 will be the only initialized registers.

R0 -> pointer to the incoming packet

R10 -> pointer to the stack frame

**eBPF calling convention**
* R0: return value from function calls, and exit value for eBPF programs
* R1 - R5: arguments for function calls
* R6 - R9: callee saved registers that function calls will preserve
* R10: read-only frame pointer to access stack
