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
# Instruction set
# Vector Table, interruptions, exception