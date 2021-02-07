2 32bits Timers with interrupts. The timers will count down each main clock cycle and trig an interrupt when they reach zero. Each Timer can be paused and resumed. The current value is available for read & write at any time. 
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