## Contents
1) [Basic Firmware] (#Basic Firmware)  

2) [Communication Protocol] (#Communication Protocol)  
 
3) [Expanded Firmware (PWM flow rate)] (#Expanded Firmware)  

4) [Controlling Valves vs Pumps] (#Controlling Valves vs Pumps)



#Communication Protocol
##Attempt 1
Messages will be sent from the GUI to the Arduino in the format: <br>
<table>

<tr>
<td> Start Signal </td> 
<td> Pump I.d. </td>
<td> PWM value </td>
<td> End Signal </td> 
</tr>

<tr>
<td> s </td>
<td> xxxx </td>
<td> yyyy </td>
<td> e </td>
</tr>

</table>
xxxx represents the pump number to control
yyyy represents the PWM value to apply to the selected pump 
's' and 'e' are characters signifying the start and end of the message, respectively 
Therefore, and example message will take the form: 's00012100e' , which translates to,
"apply the PWM value 2100 to pump 1".

This system is flawed in that it wastes bandwidth with start and end characters which are proved to be unnecessary for reliable communication.

