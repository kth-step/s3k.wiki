
# S3K resources

S3K's resource management model is based on capabilities.
Capabilities are tokens give access to system resources.
In S3K we have the following resources:

* Processes: An independent entities that carries out instructions of a programs. Their resources are determined by the capabilities they own. Processes are handled by Monitor capabilities.
* Physical Memory and Devices: Access to RAM, scratchpad, disks, and so on. Handled by Memory Slice and PMP capabilities.
* Execution Time: Allows a process to execute on the CPU. Handled by Time Slice capabilities.
* IPC: Allows a process to securely communicate with other processes. Handled by Channel and Socket capabilities.

## Processes

A process in S3K consists of a process control block (PCB) and capability table (ctable).
The PCB is the execution context of a process which includes:
* Process ID
* Process State defined by the following flags:
  - BUSY: The process is currently running or locked by another process.
  - WAITING: The process is waiting for an IPC call.
  - SUSPENDED: The process has been suspended.
* Timeout: When the process times out when waiting for IPC.
* General Purpose Registers from RISC-V
  - Program Counter (`pc`): Stores the memory address of the next instruction to be fetched and executed.
  - Return Address (`ra`): Holds the address of the instruction to return to after a function call.
  - Stack Pointer (`sp`): Points to the top of the stack, a data structure used for function calls, local variable storage, and other temporary data.
  - Global Pointer (`gp`): Points to a fixed location in memory where global variables are stored.
  - Thread Pointer (`tp`): Points to a thread-local storage area, used for thread-specific data.
  - Argument Registers (`a0-a7`): Used to pass arguments to functions.
  - Temporary Register (`t0-t6`): General-purpose registers used for temporary values during calculations.
  - Saved Register (`s0-s11`): Used to save the values across function calls.
* Virtual S3K Registers
  - Trap Program Counter (`tpc`): Stores the address of the trap handler. 
  - Trap Stack Pointer (`tsp`): Stores the base stack pointer of the trap handler
  - Exception Program Counter (`epc`): Stores the address of the instruction that caused an exception.
  - Exception Stack Pointer (`esp`): Stores the value of the stack pointer when an exception occured.
  - Exception Cause (`ecause`): Indicates the reason for the exception, such as an illegal instruction or a memory access violation.
  - Exception Value (`eval`): Contains additional information about the exception, such as the address of the memory access that caused a memory access violation.
  - Servicing Time (`servtime`): Stores the minimal amount of execution time required by the server to access IPC calls.
* PMP registers, configured using PMP capabilities.
  - PMP configuration registers 0-7: Determines the RWX permissions of PMP regions.
  - PMP address registers 0-7: Determines the PMP regions.

The ctable is a fixed size array containing the capabilities belonging to the process.
The capabilities in the table grants the process access to resources.
How these capabilities work is described in [[#MonitorCapability]]


