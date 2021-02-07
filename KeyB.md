he KeyB chip stores keyboard events in a 16 entries ring buffer. It is required to pull the events out of the buffer frequently enough to avoid buffer overflow.
A read from the address 0x13000 will pop an event out of the buffer. 

An event word is structured as follows:
 <table style="width:100%">
  <tr>
    <th>15</th>
    <th>0=KeyPress, 1=KeyRelease</th>
  </tr>
  <tr>
    <td>14</td>
    <td>Alt State</td>
  </tr>
  <tr>
    <td>13</td>
    <td>Control state</td>
  </tr>
  <tr>
    <td>12</td>
    <td>Shift state</td>
  </tr>
  <tr>
    <td>11</td>
    <td>Insert state</td>
  </tr>
  <tr>
    <td>10</td>
    <td>Scroll Lock state</td>
  </tr>
  <tr>
    <td>9</td>
    <td>Num Lock state</td>
  </tr>
  <tr>
    <td>8</td>
    <td>Caps Lock state</td>
  </tr>
  <tr>
    <td>0-7</td>
    <td>Key code</td>
  </tr>
</table> 

The keyboard type can be read from the 0x13001 address : 0=QWERTY, 1=AZERTY (more to come).
