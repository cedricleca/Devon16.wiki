2 32bits Timers with interrupts. The timers will count down each main clock cycle and trig an interrupt when they reach zero. If the Loop bit is set, then the CurrentValue is automatically reloaded from the BaseValue.
Each Timer can be paused and resumed. The current value is available for read & write at any time. 

0x14000 TimersControl:
 <table style="width:100%">
  <tr>
    <th>15-4</th>
    <th>3</th>
    <th>2</th>
    <th>1</th>
    <th>0</th>
  </tr>
  <tr>
    <th></th>
    <th>LOOP Timer B</th>
    <th>RUN TimerB</th>
    <th>LOOP Timer A</th>
    <th>RUN TimerA</th>
  </tr>
</table>  

* 0x14001 TimerA_Base : base TimerA value (32bits)
* 0x14003 TimerA_Value : current TimerA value (32bits)
* 0x14005 TimerB_Base : current TimerB value (32bits)
* 0x14007 TimerB_Value : current TimerB value (32bits)
