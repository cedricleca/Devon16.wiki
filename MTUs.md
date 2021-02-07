2 Memory Transfer units (MTUA, MTUB) are available. 

They can perform memory to memory transfers while the CPU is working. They have dedicated Main Bus slots & GFX Bus slots. 

On a 16 cycle window : MTUA reads at cycle 2 and writes at cycle 6. MTUB reads at cycle 10 and writes at cycle 14. 

If either Src or Dst of a MTU is in Page 4,5,6 or 7 (0x40000-0x7FFFF = GFXRAM), then it will only operate in the first 16 cycles of a 32 cycles window. 

A MTU’s Src or Dst pointer can only hold a 16 bits address which is combined to a page register to form the final address. If during operation the address register overflows, it will cycle back to 0. 

Each MTU unit has a width, src stride and dst stride. It can be paused and ran via the control register: bit0=MTUB_Run, bit1=MTUA_Run.
