# Main Bus and GFX Bus
The MMU chip handles access to the memory buses and chip control registers. 

Access to the GFX RAM & Cortico control registers are done via the GFX Bus. All other accesses are done via the Main Bus. 

The CPU and MTUs can access the Main Bus while Cortico accesses the GFX Bus.
Cortico has absolute priority on the GFX Bus.
# Fast RAM
Fast RAM (0x80000-0x9FFFF) and Control registers (0x10000-0x1FFFF) can be accessed via the Main Bus at full speed (1 Read/Write = 2 Main-Clock cycle). 

All other areas (including GFX RAM, ROM and ROM-Cartridge) can only be accessed on Even Cycles.
# Access scheduling
## Access to the Fast RAM (Main Bus)
16-Cycles frame
 <table style="width:100%">
  <tr>
    <th>0</th>
    <th>2</th>
    <th>4</th>
    <th>6</th>
    <th>8</th>
    <th>10</th>
    <th>12</th>
    <th>14</th>
  </tr>
  <tr>
    <th>CPU</th>
    <th>MTUASrc</th>
    <th>CPU</th>
    <th>MTUADst</th>
    <th>CPU</th>
    <th>MTUBSrc</th>
    <th>CPU</th>
    <th>MTUBDst</th>
  </tr>
</table> 

## Access to ROM/Cartridge (Main Bus)
16-Cycles frame
 <table style="width:100%">
  <tr>
    <th>0</th>
    <th>4</th>
    <th>8</th>
    <th>12</th>
  </tr>
  <tr>
    <th>CPU / MTUASrc</th>
    <th>CPU / MTUADst</th>
    <th>CPU / MTUBSrc</th>
    <th>CPU / MTUBDst</th>
  </tr>
</table> 

## Access to the GFX RAM (GFX Bus)
32-Cycles frame
 <table style="width:100%">
  <tr>
    <th>0</th>
    <th>2</th>
    <th>4</th>
    <th>6</th>
    <th>8</th>
    <th>10</th>
    <th>12</th>
    <th>14</th>
    <th>16</th>
    <th>18</th>
    <th>20</th>
    <th>22</th>
    <th>24</th>
    <th>26</th>
    <th>28</th>
    <th>30</th>
  </tr>
  <tr>
    <th>BPL0</th>
    <th>MTUASrc</th>
    <th>BPL1</th>
    <th>MTUADst</th>
    <th>BPL2</th>
    <th>MTUBSrc</th>
    <th>BPL3</th>
    <th>MTUBDst</th>
    <th>OVL0</th>
    <th>CPU</th>
    <th>OVL1</th>
    <th>CPU</th>
    <th>OVL2</th>
    <th>CPU</th>
    <th>OVL3</th>
    <th>CPU</th>
  </tr>
</table> 

Any inactive MTU, BPL or OVL slot will be granted to the CPU instead.

If a MTU has its Src or Dst channel accessing the GFX RAM, and its other channel accessing any other area, then both its Src & Dst channels will be inactive during cycle [16 to 31] and these slots will be granted to the CPU.

# General Mapping
 <table style="width:100%">
  <tr>
    <th>64KW ROM</th>
    <th>0x0000-0xFFFF</th>
  </tr>
  <tr>
    <th>64KW Chips Regs</th>
    <th>0x10000-0x1FFFF coprocessors control registers</th>
  </tr>
  <tr>
    <th>128KW Cartridge ROM</th>
    <th>0x20000-0x3FFFF 256Kb CPU only access optional ROM cartridge</th>
  </tr>
  <tr>
    <th>128KW GFX RAM</th>
    <th>0x40000-0x5FFFF 256Kb CRTC/CPU access RAM</th>
  </tr>
  <tr>
    <th>128KW Extra GFX RAM</th>
    <th>0x60000-0x7FFFF Optional</th>
  </tr>
  <tr>
    <th>128KW RAM</th>
    <th>0x80000-0x9FFFF 256Kb CPU only access RAM</th>
  </tr>
  <tr>
    <th>128KW Extra RAM</th>
    <th>0xA0000-0xBFFFF Optional</th>
  </tr>
</table> 

# Memory Map Registers
* 0x10000 : bit0=ExtraGFXRAM, bit1=ExtraCPURAM
* 0x10001 : MMU_ROMSize_Hi
* 0x10002 : MMU_ROMSize_Lo
* 0x10003 : MMU_CartridgeSize_Hi
* 0x10004 : MMU_CartridgeSize_Lo

# Control Registers Mapping
## MMU Control Registers
* 0x10000 : MMU_MemLayout
* 0x10001 : MMU_ROMSize_Hi
* 0x10002 : MMU_ROMSize_Lo
* 0x10003 : MMU_CartridgeSize_Hi
* 0x10004 : MMU_CartridgeSize_Lo

## JKev Control Registers
* 0x11000: JKev_R_A_OSC0_OSCSTEP_HI        
* 0x11001: JKev_R_A_OSC0_OSCSTEP_LOW    
* 0x11002: JKev_R_A_OSC0_WAVEAMPLITUDE    
* 0x11003: JKev_R_A_OSC1_OSCSTEP_HI        
* 0x11004: JKev_R_A_OSC1_OSCSTEP_LOW    
* 0x11005: JKev_R_A_OSC1_WAVEAMPLITUDE    
* 0x11006: JKev_R_A_PREMODOFFSET        
* 0x11007: JKev_R_A_OUT                    
* 0x11008: JKev_R_A_SMOOTH                
* 0x11009: JKev_R_B_OSC0_OSCSTEP_HI        
* 0x1100A: JKev_R_B_OSC0_OSCSTEP_LOW    
* 0x1100B: JKev_R_B_OSC0_WAVEAMPLITUDE    
* 0x1100C: JKev_R_B_OSC1_OSCSTEP_HI        
* 0x1100D: JKev_R_B_OSC1_OSCSTEP_LOW    
* 0x1100E: JKev_R_B_OSC1_WAVEAMPLITUDE    
* 0x1100F: JKev_R_B_PREMODOFFSET        
* 0x11010: JKev_R_B_OUT                    
* 0x11011: JKev_R_B_SMOOTH                
* 0x11012: JKev_L_A_OSC0_OSCSTEP_HI        
* 0x11013: JKev_L_A_OSC0_OSCSTEP_LOW    
* 0x11014: JKev_L_A_OSC0_WAVEAMPLITUDE    
* 0x11015: JKev_L_A_OSC1_OSCSTEP_HI        
* 0x11016: JKev_L_A_OSC1_OSCSTEP_LOW    
* 0x11017: JKev_L_A_OSC1_WAVEAMPLITUDE    
* 0x11018: JKev_L_A_PREMODOFFSET        
* 0x11019: JKev_L_A_OUT                    
* 0x1101A: JKev_L_A_SMOOTH                
* 0x1101B: JKev_L_B_OSC0_OSCSTEP_HI        
* 0x1101C: JKev_L_B_OSC0_OSCSTEP_LOW    
* 0x1101D: JKev_L_B_OSC0_WAVEAMPLITUDE    
* 0x1101E: JKev_L_B_OSC1_OSCSTEP_HI        
* 0x1101F: JKev_L_B_OSC1_OSCSTEP_LOW    
* 0x11020: JKev_L_B_OSC1_WAVEAMPLITUDE    
* 0x11021: JKev_L_B_PREMODOFFSET        
* 0x11022: JKev_L_B_OUT                    
* 0x11023: JKev_L_B_SMOOTH           

## Cortico Control Registers
* 0x12000: Cort_H                         
* 0x12001: Cort_V                         
* 0x12002: Cort_INT_H                     
* 0x12003: Cort_INT_V                     
* 0x12004: Cort_Control                
* 0x12005: Cort_BPL0_BaseAdd_H
* 0x12006: Cort_BPL0_BaseAdd_L
* 0x12007: Cort_BPL0_CurAdd_H
* 0x12008: Cort_BPL0_CurAdd_L
* 0x12009: Cort_BPL0_Shift
* 0x1200A: Cort_BPL0_Stride
* 0x1200B: Cort_BPL0_VStart
* 0x1200C: Cort_BPL0_VEnd     
* 0x1200D: Cort_BPL0_HStart
* 0x1200E: Cort_BPL0_HEnd     
* 0x1200F: Cort_BPL1_BaseAdd_H
* 0x12010: Cort_BPL1_BaseAdd_L
* 0x12011: Cort_BPL1_CurAdd_H
* 0x12012: Cort_BPL1_CurAdd_L
* 0x12013: Cort_BPL1_Shift
* 0x12014: Cort_BPL1_Stride
* 0x12015: Cort_BPL1_VStart
* 0x12016: Cort_BPL1_VEnd     
* 0x12017: Cort_BPL1_HStart
* 0x12018: Cort_BPL1_HEnd     
* 0x12019: Cort_BPL2_BaseAdd_H
* 0x1201A: Cort_BPL2_BaseAdd_L
* 0x1201B: Cort_BPL2_CurAdd_H
* 0x1201C: Cort_BPL2_CurAdd_L
* 0x1201D: Cort_BPL2_Shift
* 0x1201E: Cort_BPL2_Stride
* 0x1201F: Cort_BPL2_VStart
* 0x12020: Cort_BPL2_VEnd     
* 0x12021: Cort_BPL2_HStart
* 0x12022: Cort_BPL2_HEnd     
* 0x12023: Cort_BPL3_BaseAdd_H
* 0x12024: Cort_BPL3_BaseAdd_L
* 0x12025: Cort_BPL3_CurAdd_H
* 0x12026: Cort_BPL3_CurAdd_L
* 0x12027: Cort_BPL3_Shift
* 0x12028: Cort_BPL3_Stride
* 0x12029: Cort_BPL3_VStart
* 0x1202A: Cort_BPL3_VEnd             
* 0x1202B: Cort_BPL3_HStart         
* 0x1202C: Cort_BPL3_HEnd             
* 0x1202D: Cort_BPL4_BaseAdd_H    
* 0x1202E: Cort_BPL4_BaseAdd_L    
* 0x1202F: Cort_BPL4_CurAdd_H     
* 0x12030: Cort_BPL4_CurAdd_L     
* 0x12031: Cort_BPL4_Shift         
* 0x12032: Cort_BPL4_Stride     
* 0x12033: Cort_BPL4_VStart     
* 0x12034: Cort_BPL4_VEnd         
* 0x12035: Cort_BPL4_HStart     
* 0x12036: Cort_BPL4_HEnd         
* 0x12037: Cort_BPL5_BaseAdd_H    
* 0x12038: Cort_BPL5_BaseAdd_L    
* 0x12039: Cort_BPL5_CurAdd_H     
* 0x1203A: Cort_BPL5_CurAdd_L     
* 0x1203B: Cort_BPL5_Shift         
* 0x1203C: Cort_BPL5_Stride     
* 0x1203D: Cort_BPL5_VStart     
* 0x1203E: Cort_BPL5_VEnd         
* 0x1203F: Cort_BPL5_HStart     
* 0x12040: Cort_BPL5_HEnd         
* 0x12041: Cort_BPL6_BaseAdd_H    
* 0x12042: Cort_BPL6_BaseAdd_L    
* 0x12043: Cort_BPL6_CurAdd_H     
* 0x12044: Cort_BPL6_CurAdd_L     
* 0x12045: Cort_BPL6_Shift         
* 0x12046: Cort_BPL6_Stride     
* 0x12047: Cort_BPL6_VStart     
* 0x12048: Cort_BPL6_VEnd         
* 0x12049: Cort_BPL6_HStart     
* 0x1204A: Cort_BPL6_HEnd         
* 0x1204B: Cort_BPL7_BaseAdd_H    
* 0x1204C: Cort_BPL7_BaseAdd_L    
* 0x1204D: Cort_BPL7_CurAdd_H     
* 0x1204E: Cort_BPL7_CurAdd_L     
* 0x1204F: Cort_BPL7_Shift         
* 0x12050: Cort_BPL7_Stride     
* 0x12051: Cort_BPL7_VStart     
* 0x12052: Cort_BPL7_VEnd         
* 0x12053: Cort_BPL7_HStart     
* 0x12054: Cort_BPL7_HEnd         
* 0x12100 -> 0x1211F: Cort_Clut00 to Cort_Clut1F

## Keyboard & Gamepad Control Registers
* 0x13000: KeyB_Pop
* 0x13001: KeyB_Type

## Timer Control Registers
* 0x14000 TimersControl
* 0x14001 TimerA_Base_H
* 0x14002 TimerA_Base_L
* 0x14003 TimerA_Value_H
* 0x14004 TimerA_Value_L
* 0x14005 TimerB_Base_H
* 0x14006 TimerB_Base_L
* 0x14007 TimerB_Value_H
* 0x14008 TimerB_Value_L

## MTU Control Registers
* 0x15000 MTU_Control        
* 0x15001 MTUA_Src_Page    
* 0x15002 MTUA_Src_Addr    
* 0x15003 MTUA_Dst_Page    
* 0x15004 MTUA_Dst_Addr    
* 0x15005 MTUA_Src_Stride    
* 0x15006 MTUA_Dst_Stride    
* 0x15007 MTUA_Width        
* 0x15008 MTUA_Size        
* 0x15009 MTUB_Src_Page    
* 0x1500A MTUB_Src_Addr    
* 0x1500B MTUB_Dst_Page    
* 0x1500C MTUB_Dst_Addr    
* 0x1500D MTUB_Src_Stride    
* 0x1500E MTUB_Dst_Stride    
* 0x1500F MTUB_Width        
* 0x15010 MTUB_Size       
## DISK Control Registers
* 0x16000
