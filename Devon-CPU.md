# General architecture
ITOF, FTOI, FOP instructions documented there are not supported in the current version of the chip.

# Pipeline
## Normal Instruction pipeline
* GetInst0
* [ GetInst1 ]
* Decode
* [ PreDecrGet ]
* [ GetOP0 ]
* [ GetOP1 ]
* Exec
* [ PreDecrPut ]
* [ PutRes0 ]
* [ PutRes1 ]

## Exception pipeline
* Exception_ComputeVectorAdd
* Exception_GetVector0
* Exception_GetVector1
* Exception_StackRet0
* Exception_StackRet1
* Exception_StackSR
* Exception_Jmp

# Registers
 <table style="width:100%">
  <tr>
    <th>General Register (32 bits)</th>
    <th>Stored Register (32 bits) (SSLOAD/SSAVE/SSWAP)</th>
  </tr>
  <tr>
    <td>R0</td>
    <td>S0</td>
  </tr>
  <tr>
    <td>R1</td>
    <td>S1</td>
  </tr>
  <tr>
    <td>R2</td>
    <td>S2</td>
  </tr>
  <tr>
    <td>R3</td>
    <td>S3</td>
  </tr>
  <tr>
    <td>R4</td>
    <td>S4</td>
  </tr>
  <tr>
    <td>R5</td>
    <td>S5</td>
  </tr>
  <tr>
    <td>R6</td>
    <td>S6</td>
  </tr>
  <tr>
    <td>R7 Stack pointer Stack pointer (JSR/BSR, RTS, RTE)</td>
    <td>S7</td>
  </tr>
</table> 
 <table style="width:100%">
  <tr>
    <th>Control Register</th>
    <th></th>
  </tr>
  <tr>
    <td>PC</td>
    <td>Program counter</td>
  </tr>
  <tr>
    <td>SR</td>
    <td>State register (N = Strictly negative, Z = Zero, Halt = Halt/Run)</td>
  </tr>
  <tr>
    <td>INTMASK</td>
    <td>Interrpution mask</td>
  </tr>
  <tr>
    <td>VBASE</td>
    <td>Address of the Vector Table</td>
  </tr>
</table> 

# Addressing modes
 <table style="width:100%">
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Syntax</th>
    <th>Range</th>
  </tr>
  <tr>
    <td>REG</td>
    <td>Register</td>
    <td>Rn</td>
    <td>n [0..7]</td>
  </tr>
  <tr>
    <td>XREG</td>
    <td>Indirect Register</td>
    <td>(Rn)</td>
    <td>n [0..7]</td>
  </tr>
  <tr>
    <td>XREGINC</td>
    <td>Indirect Register with post-incrementation</td>
    <td>(Rn)+</td>
    <td>n [0..7]</td>
  </tr>
  <tr>
    <td>XREGDEC</td>
    <td>Indirect Register with pre-decrementation</td>
    <td>-(Rn)</td>
    <td>n [0..7], +1 clock cycle cost</td>
  </tr>
  <tr>
    <td>IM4</td>
    <td>Immediat 4bits</td>
    <td>#!n</td>
    <td>n [-8..+7]</td>
  </tr>
  <tr>
    <td>IM20</td>
    <td>Immediat 20bits</td>
    <td>#n</td>
    <td>n [-512k..+512k-1], 2 words instruction</td>
  </tr>
  <tr>
    <td>XEA20.W</td>
    <td>Absolute Memory Address. Word</td>
    <td>$n</td>
    <td>n [-512k..+512k-1], 2 words instruction, 1 word operand</td>
  </tr>
  <tr>
    <td>XEA20.L</td>
    <td>Absolute Memory Address. Long Word (2 memory accesses)</td>
    <td>$n</td>
    <td>n [-512k..+512k-1], 2 words instruction, 2 word operand</td>
  </tr>
</table> 

# Instruction set
## spare 11 (opcode=5b) instructions
### ADD, MUL, SUB, DIV, MOD

IM4, IM20, XEA20.L
 <table style="width:100%">
  <tr>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>DIR</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>AM</th>
    <th>AM</th>
    <th>AM</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
  </tr>
</table> 

REG, XREG, REG+, -REG
 <table style="width:100%">
  <tr>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>DIR</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>AM</th>
    <th>AM</th>
    <th>AM</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>1</th>
  </tr>
</table> 

* OPC = opcode
* DIR = direction (0 = To register, 1 = From register)
* REG = register
* AM = Addressing mode
* OP = operand
* 32bits operations only.

### MOV, XOR, OR, AND

IM4, IM20, XEA20.W, XEA20.L
 <table style="width:100%">
  <tr>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>DIR</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>AM</th>
    <th>AM</th>
    <th>AM</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
  </tr>
</table> 

### MOVI

IM8
 <table style="width:100%">
  <tr>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
  </tr>
</table> 

REG, XREG, REG+, -REG
 <table style="width:100%">
  <tr>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>DIR</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>AM</th>
    <th>AM</th>
    <th>AM</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>W/L</th>
  </tr>
</table> 

* OPC = opcode
* DIR = direction (0 = To register, 1 = From register)
* REG = register
* AM = Addressing mode
* OP = operand
* W/L = Length (0 = Word, 1 = Long)

### MOVB

XREG, REG+, -REG
 <table style="width:100%">
  <tr>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>DIR</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>AM</th>
    <th>AM</th>
    <th>AM</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>0</th>
  </tr>
</table> 

* OPC = opcode
* DIR = direction (0 = To register, 1 = From register)
* REG = register
* AM = Addressing mode
* OP = operand 

1 single byte is written to or from a register to the higher or lower 8bits of a word at a memory location.
The Address in the indirection register has an extra bit to specify whether the Hi or Lo byte of the word is targeted:
 <table style="width:100%">
  <tr>
    <th>20 bits</th>
    <th>1 bit</th>
  </tr>
  <tr>
    <td>Regular Word Address</td>
    <td>Byte select (Lo/Hi)</td>
  </tr>
</table> 

### SOP (SSAVE, SLOAD, SSWAP)

XREG, REG+, -REG
 <table style="width:100%">
  <tr>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>M</th>
    <th>M</th>
    <th>M</th>
    <th>R0</th>
    <th>R1</th>
    <th>R2</th>
    <th>R3</th>
    <th>R4</th>
    <th>R5</th>
    <th>R6</th>
    <th>R7</th>
  </tr>
</table> 

* M = Mode : SSAVE, SLOAD, SSWAP
* Stores, restores, swaps between Sn & Rn registers.

### JMP/BRA, JSR/BSR

 <table style="width:100%">
  <tr>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>M</th>
    <th>CND</th>
    <th>CND</th>
    <th>CND</th>
    <th>AM</th>
    <th>AM</th>
    <th>AM</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
  </tr>
</table> 

* M = Mode : 0 = Relative to R7 (BRA, BSR), 1 = Absolute (JMP, JSR)
* CND = Condition: N=Negative, P=Strictly positive, Z=Zero
* Syntax: `JMP.NP R3`

### SHIFT (ASL, ASR, LSL, LSR, ROL, ROR)

 <table style="width:100%">
  <tr>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>M</th>
    <th>M</th>
    <th>M</th>
    <th>AM</th>
    <th>AM</th>
    <th>RS</th>
    <th>RS</th>
    <th>RS</th>
    <th>RD</th>
    <th>RD</th>
    <th>RD</th>
  </tr>
</table> 

* M = Mode: ASR, LSL, LSR, ROL, ROR, ROXL, ROXR
* AM = Addressing mode for the destination register: REG, XREG, +XREG, -XREG
* RS = Source register
* RD = Destination register
* Syntax: `ASR R3, R5`

### SHIFTI (same as SHIFT but with immediate addressing)

 <table style="width:100%">
  <tr>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>M</th>
    <th>M</th>
    <th>M</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>N</th>
    <th>N</th>
    <th>N</th>
    <th>N</th>
    <th>N</th>
  </tr>
</table> 

* M = Mode: ASR, LSL, LSR, ROL, ROR, ROXL, ROXR
* Reg = register t oshift
* N = Number of shifts
* Syntax: `ASRI #19, R5`

### BOP (BCLR, BSET, BNOT, BTST, BCPY)

 <table style="width:100%">
  <tr>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>M</th>
    <th>M</th>
    <th>M</th>
    <th>AM</th>
    <th>AM</th>
    <th>RS</th>
    <th>RS</th>
    <th>RS</th>
    <th>RD</th>
    <th>RD</th>
    <th>RD</th>
  </tr>
</table> 

* M = Mode: BCLR, BSET, BNOT, BTST, BCPY(Set the bit to the value of the Z bit of SR)
* AM = Addressing mode for the destination register: REG, XREG, +XREG, -XREG
* RS = Source register
* RD = Destination register
* Syntax: `BSET R3, R5`

### BOPI (same as BOP but with immediate addressing)

 <table style="width:100%">
  <tr>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>M</th>
    <th>M</th>
    <th>M</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>N</th>
    <th>N</th>
    <th>N</th>
    <th>N</th>
    <th>N</th>
  </tr>
</table> 

* M = Mode: BCLR, BSET, BNOT, BTST, BCPY(Set the bit to the value of the Z bit of SR)
* Reg = register
* N = Index of the bit
* Syntax: `BTST #19, R5`

## spare 8 (opcode=3b) instructions

### EXT

 <table style="width:100%">
  <tr>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>M</th>
    <th>M</th>
    <th>0</th>
    <th>0</th>
    <th>0</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>Reg</th>
  </tr>
</table> 

* M = Mode: EXT4,  EXT8,  EXT16,  EXT20

### SWP

 <table style="width:100%">
  <tr>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>LS</th>
    <th>WHS</th>
    <th>WLS</th>
    <th>0</th>
    <th>0</th>
    <th>Reg</th>
    <th>Reg</th>
    <th>Reg</th>
  </tr>
</table> 

* LS = Long Swap: swap Hi-Word and Lo-Word
* WHS = Hi-Word Swap: Swap the 2 bytes in the Hi-Word  
* WLS = Lo-Word Swap: Swap the 2 bytes in the Lo-Word

### TRAP

 <table style="width:100%">
  <tr>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>0</th>
    <th>AM</th>
    <th>AM</th>
    <th>AM</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
  </tr>
</table> 

Trigs a TRAP exception.

### NOT

XEA20.W, XEA20.L
 <table style="width:100%">
  <tr>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>0</th>
    <th>AM</th>
    <th>AM</th>
    <th>AM</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
  </tr>
</table> 

REG, XREG, REG+, -REG
 <table style="width:100%">
  <tr>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>0</th>
    <th>AM</th>
    <th>AM</th>
    <th>AM</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>1</th>
  </tr>
</table> 

### NEG

XEA20.W, XEA20.L
 <table style="width:100%">
  <tr>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>0</th>
    <th>AM</th>
    <th>AM</th>
    <th>AM</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
  </tr>
</table> 

REG, XREG, REG+, -REG
 <table style="width:100%">
  <tr>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>0</th>
    <th>AM</th>
    <th>AM</th>
    <th>AM</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>1</th>
  </tr>
</table> 

### INTMASK

XEA20.W, XEA20.L
 <table style="width:100%">
  <tr>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>I0</th>
    <th>I1</th>
    <th>I2</th>
    <th>I3</th>
    <th>I4</th>
    <th>I5</th>
    <th>I6</th>
    <th>I7</th>
  </tr>
</table> 

### VBASE

XEA20.W, XEA20.L
 <table style="width:100%">
  <tr>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>0</th>
    <th>AM</th>
    <th>AM</th>
    <th>AM</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
  </tr>
</table> 

REG, XREG, REG+, -REG
 <table style="width:100%">
  <tr>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>0</th>
    <th>AM</th>
    <th>AM</th>
    <th>AM</th>
    <th>OP</th>
    <th>OP</th>
    <th>OP</th>
    <th>1</th>
  </tr>
</table> 


## spare 0 (opcode=8b) instructions

### HALT, RESET, RTS, RTE, NOP, CHKX

 <table style="width:100%">
  <tr>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
    <th>OPC</th>
  </tr>
</table> 


# Vector Table, interruptions, exception
The Vector table is by default located at address 0 (ROM). The VBASE instruction can be used to relocate the whole table to another address.

<table style="width:100%">
  <tr>
    <th>Address</th>
    <th>Exception name</th>
  </tr>
  <tr>
    <th>0</th>
    <th>ResetPC</th>
  </tr>
  <tr>
    <th>1</th>
    <th>ResetStack</th>
  </tr>
  <tr>
    <th>2</th>
    <th>BusError</th>
  </tr>
  <tr>
    <th>3</th>
    <th>BadInstruction</th>
  </tr>
  <tr>
    <th>4</th>
    <th>DivideByZero</th>
  </tr>
  <tr>
    <th>...</th>
    <th></th>
  </tr>
  <tr>
    <th>0xf</th> 
    <th>ExternalInterrupt0</th>
  </tr>
  <tr>
    <th>0x10</th>
    <th>ExternalInterrupt1</th>
  </tr>
  <tr>
    <th>0x11</th>
    <th>ExternalInterrupt2</th>
  </tr>
  <tr>
    <th>0x12</th> 
    <th>ExternalInterrupt3</th>
  </tr>
  <tr>
    <th>0x13</th>
    <th>ExternalInterrupt4</th>
  </tr>
  <tr>
    <th>0x14</th>
    <th>ExternalInterrupt5</th>
  </tr>
  <tr>
    <th>0x15</th>
    <th>ExternalInterrupt6</th>
  </tr>
  <tr>
    <th>0x16</th>
    <th>ExternalInterrupt7</th>
  </tr>
  <tr>
    <th>...</th>
    <th></th>
  </tr>
  <tr>
    <th>0x1f</th>
    <th>Trap0</th>
  </tr>
  <tr>
    <th>0x20</th>
    <th>Trap1</th>
  </tr>
  <tr>
    <th>0x21</th>
    <th>Trap2</th>
  </tr>
  <tr>
    <th>0x22</th>
    <th>Trap3</th>
  </tr>
  <tr>
    <th>0x23</th>
    <th>Trap4</th>
  </tr>
  <tr>
    <th>0x24</th>
    <th>Trap5</th>
  </tr>
  <tr>
    <th>0x25</th>
    <th>Trap6</th>
  </tr>
  <tr>
    <th>0x26</th>
    <th>Trap7</th>
  </tr>
  <tr>
    <th>0x27</th>
    <th>Trap8</th>
  </tr>
  <tr>
    <th>0x28</th>
    <th>Trap9</th>
  </tr>
  <tr>
    <th>0x29</th>
    <th>Trapa</th>
  </tr>
  <tr>
    <th>0x2a</th>
    <th>Trapb</th>
  </tr>
  <tr>
    <th>0x2b</th>
    <th>Trapc</th>
  </tr>
  <tr>
    <th>0x2c</th>
    <th>Trapd</th>
  </tr>
  <tr>
    <th>0x2d</th>
    <th>Trape</th>
  </tr>
  <tr>
    <th>0x2e</th>
    <th>Trapf</th>
  </tr>
</table>
