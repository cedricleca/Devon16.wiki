# General architecture
Lo-Resolution. 4 Bitplanes + 4 Overlay Bitplanes with independant base, stride, shift. 
Hi-Resolution support : under discussion.
32 entries CLUT. Each CLUT entry is 12 bits (R:3, G:3, B:3).

# Modes of operation
## Overlay Mode A
In mode A, bitplanes 0 to 3 (Background) give access to CLUT[0..15] and bitplanes 4 to 7 (overlay) give access to CLUT[17..31]. In this mode, the overlay color 0 (CLUT[16]) is used for transparency, thus never displayed.
## Overlay Mode B
In mode B, bitplanes 0 to 4 (Background) give access to CLUT[0..31]. Bitplanes 5 to 7 (overlay) give access to 7 CLUT entries. 
The OverlayBPL4Fill bit is used to fill the bit 0 of the OverlayCLUTIndex, allowing selection of even or odd CLUT entries for the overlay:
* OverlayBPL4Fill = 0 -> CLUT[18, 20, 22, 24, 26, 28, 30], CLUT[16] is transparent
* OverlayBPL4Fill = 1 -> CLUT[19, 21, 23, 25, 27, 29, 31], CLUT[17] is transparent

# Frame structure
NTSC like video output.
59.97 frames per second = 268 800 main-clock cycles per frame. 

1 frame is 262.5 rasters long, 1024 cycles each. 

Each frame starts by a 19456 cycles VBlank (19 rasters) with no signal output. 

Actual signal output starts at raster 20 and stops after raster 262 is completed, followed by 512 cycles with no output.
Raster Freq = 15734 Hz. 

In lo-res, each raster is structured in 26 packs, 32 cycles (=16 pixels) each, followed by a 192 cycles HBlank  (no signal output). 

So the maximum theoric display space is 416x242.

In lo-res, each pack is a 32 cycles time slot during which pixels data must be streamed from the GFXRAM, shifted and combined to the BPL buffers. Each cycle, the BPL buffers are shifted and the leftmost bits are combined to form the clut index. The CLUT entry for the next pixel is retrieved and output to the RGB DACs.

[Hi-Res] 52 Packs (each 16 cycles) ???

# General Control Registers
* ControlRegister,
 <table style="width:100%">
  <tr>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>1</th>
    <th>8</th>
  </tr>
  <tr>
    <td>VBL</td>
    <td>HBL</td>
    <td>OverlayBPL4Fill</td>
    <td>OverlayMode</td>
    <td>BPLEnable</td>
  </tr>
</table> 

> * BPLEnable : controls activation of each individual bitplane.
> * OverlayMode : 0=Overlay Mode A, 1=Overlay Mode B.
> * OverlayBPL4Fill : in Overlay Mode B, this bit is used to fill the bit 0 of the OverlayCLUTIndex, allowing selection of even or odd CLUT entries.
> * HBL : Current HBL State (ReadOnly).
> * VBL : Current VBL State (ReadOnly)

* **H**, current horizontal coord. Reset during HBL. Increment every 2 cycles (lo-res).
* **V**, current vertical coord. Reset during VBL. Increment every 1024 cycles.
* **INT_H**, **INT_V** Coord at which the GFXPos interrupt is triggered on the CPU.

# Per bitplane Control Registers
* **VStart**, Raster index where the pixel streaming starts. Prior rasters output CLUT[0] each cycle.
* **VEnd**, Raster index where the pixel streaming stops. Subsequent rasters output CLUT[0] each cycle.
* **HStart**, Index of the Pack where the pixel streaming starts. Prior signal output CLUT[0] each cycle.
* **HEnd**, index of the Pack where the pixel streaming stops. Subsequent signal output CLUT[0] each cycle.
* **BaseAdd**, Address loaded into CurAdd at the end of the VBlank.
* **CurAdd**, Address of the Word data for the current pack.
* **Stride**, added to CurAdd at the start of the HBlank.
* **Shift**, amount of right shifting.
