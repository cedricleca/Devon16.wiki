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