# Spec of the created CPU

 ## 1. External Interface
 	### 1. Generic Parameters
               * 1. The data width is generic with a minimum of 12 bit.
               * 2. The address width is generic with a minimum of 12 bit which implies a total of 2^(address width) addressable memory cells.
        ### 2. Ports
               * 1. A clock input (processor is triggered on the positive clock edge).
               * 2. A reset input (asynchronous, active low).
      	       * 3. A data bus from memory or I/O-devices to processor, size according to 1.1.1.
		*4. A data bus from processor to memory, size according to 1.1.1.
		*5. An address bus from processor to memory, size according to 1.1.2.
		*6. A 1-Bit control signal to switch between data from memory (if ‘0’) and I/O-devices (if ‘1’).
		*7.	A 1-Bit control signal to indicate write-access to the memory (active high).
		*8.	A 1-Bit control signal to indicate access to the I/O-devices (active high).
		*9.	A 1-Bit control signal to distinguish between read- (if ‘0’) and write-access (if ‘1’) to the I/O-devices.
		*10.	A 1-Bit control signal to indicate if the addressed I/O-device is ready to send/receive data to/from the processor (active high).

##2.	Structural Description
###2.1.	Internal Registers
*1.	Code and Data are accessed in the same address space (“Von Neumann” Architecture).
*2.	Four data registers
**1.	The size of these registers is based on the general data width (according to 1.1.1).
**2.2.	The initial value of these registers is 0x0.
**2.3.	The registers contain operands and results from operations; there is no restriction regarding the use of registers.
**2.4.	The content of all registers not currently used as destination of an instruction won’t change their value.
*3.	Program Counter (PC)
**3.1.	The size of the PC is based on the general address width (according to 1.1.2).
**3.2.	The initial value of the PC is 0x0.
**3.3.	After an instruction has been fetched from the code memory, PC is incremented by one and thus contains the address of the next instruction to be fetched.
**3.4.	After the PC reaches its maximum value (2^(address width) – 1), the next value is 0x0.

###2.2.	System Reset
*1.	A low level on the reset input of the processor causes the system to go in a defined state (asynchronous reset, active low).
*2.	Data registers and PC return to their initial states (according to points 2.1.2.2 and 2.1.3.2).
*3.	The internal flags return to their initial state (according to points 3.2.4.2, 3.2.5.7, 3.2.6.3 and 3.2.7.4).
 

##3.	Instructions
###3.1.	General Issues
*1.	All bits of an instruction following the OpCode (size 6 bit) and the necessary parameters to the end of the instruction are ‘don’t care’.
*2.	The instructions are distributed as follows (see point 3.3 for details):
**2.1.	Miscellaneous Instructions (2): NOP, STOP.
**2.2.	Arithmetic Instructions (4): ADD, ADDC, SUB, SUBC.
**2.3.	Logical Instructions (7): NOT, AND, OR, XOR, REA, REO, REX.
**2.4.	Shift / Rotate Instructions (7): SLL, SRL, SRA, ROL, ROLC, ROR, RORC.
**2.5.	Memory Access Instructions (5): LDC, LDD, LDR, STD, STR.
**2.6.	I/O Instructions (2): IN, OUT.
**2.7.	Jump Instructions (9): JMP, JZ, JC, JN, JO, JNZ, JNC, JNN, JNO.

3.2.	Internal Flags
3.2.1.	In order to store particular results of some operations, there are 4 internal Flags: Zero, Carry, Negative and Overflow.
3.2.2.	These flags are bits that can contain the values ‘0’ (the flag is cleared) or ‘1’ (the flag is set).
3.2.3.	The flags are only affected when a data word is written into a register (that means by the following instructions: ADD, ADDC, SUB, SUBC, NOT, AND, OR, XOR, REA, REO, REX, SLL, SRL, SRA, ROL, ROLC, ROR, RORC, LDC, LDD, LDR, IN).
3.2.4.	Zero Flag
3.2.4.1.	When executing one of the instructions listed in 3.2.3, the result is evaluated; if the value equals 0x0, the zero flag is set, otherwise it is cleared.
3.2.4.2.	The initial value of the zero flag is ‘0’.
3.2.5.	Carry Flag
3.2.5.1.	The carry flag is cleared by the following instructions: NOT, AND, OR, XOR, REA, REO, REX, ROL, ROR.
3.2.5.2.	When executing the ADD or ADDC instruction, the carry output of an unsigned addition of the two source operands is assigned to the carry flag. 
3.2.5.3.	When executing the SUB or SUBC instruction, the carry output of an unsigned addition of the first source operand and the two’s complement of the second source operand is assigned to the carry flag.
3.2.5.4.	When executing the SLL or ROLC instruction, the most significant bit of the source operand is assigned to the carry flag.
3.2.5.5.	When executing the SRL, SRA or RORC instruction, the least significant bit of the source operand is assigned to the carry flag.
3.2.5.6.	LDC, LDD, LDR and IN don’t affect the carry flag.
3.2.5.7.	The initial value of the carry flag is ‘0’.
3.2.6.	Negative Flag
3.2.6.1.	When executing the ADD, ADDC, SUB or SUBC instruction, the source operands are sign-extended by one bit; the additional bit of the result is assigned to the negative flag.
3.2.6.2.	When executing one of the remaining instructions listed in 3.2.3, the most significant bit of the result is assigned to the negative flag.
3.2.6.3.	The initial value of the negative flag is ‘0’.
3.2.7.	Overflow Flag
3.2.7.1.	When executing the ADD, ADDC, SUB or SUBC instruction, the source operands are sign-extended by one bit; if the additional bit of the result differs from the (original) most significant bit of the result, the overflow flag is set, otherwise it is cleared.
3.2.7.2.	When executing the SLL instruction, the overflow flag is set if the most significant bit of the source operand differs from the most significant bit of the result, otherwise it is cleared.
3.2.7.3.	When executing one of the remaining instructions listed in 3.2.3, the overflow flag is cleared.
3.2.7.4.	The initial value of the overflow flag is ‘0’.
