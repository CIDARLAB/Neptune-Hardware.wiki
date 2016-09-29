# Zach Section Wiki Overview
The purpose of this section is to record, in detail, what Zach Lasiuk did in regards to hardware for the iGEM 2016 team.

# Zach's Table of Contents
1) [Choosing Mechanical System](Home)  

2) [Choosing Electrical System] (Home)  

3) [Mapping Mechanical Motion] (Home)  

4) [3D Parts, solidworks --> OpenSCad,iterations] (Home)  

5) [Baseboard, wood, shelves, puzzle pieces, MEC board] (Home)  

6) [Firmware (PWM flow rate, communication protocol, controlling valves or syringes on timer, etc)] (Firmware)  

7) [Precision Calculations] (Home)  

8) [Software (Constant Flow rate, Servo/Syringe database on build page, Initalization, dispension from control page] (Home)  

9) [Initialization , what is needed(Testing servos)] (Home)  

10) [State of System for iGEM 2016] (Home)  




Welcome to the iGEM2016-Hardware wiki!

Telecommunications Protocol 
---------------------------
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
</br>
<p> xxxx represents the pump number to control </p>
</br> 
<p> yyyy represents the PWM value to apply to the selected pump </p>
</br> 
<p> 's' and 'e' are characters signifying the start and end of the message, respectively </p>
</br> 
<p> Therefore, and example message will take the form: 's00012100e' , which translates to, </p>
</br>
<p> "apply the PWM value 2100 to pump 1" </p>

