## Proportional and Integral tuning 
> Aim: In this section we will tune the Proportional (P) and integral (I) components of our controller. The P and I (also d but we will leave that for now) work on the ***Error*** between the ***Setpoint*** and the ***Gyro***. We can do that by maximising the amount of error seen by the controller. Feedforward applies a control output prior to the 

## Pre-work.  
**Important**: It is essential to get a good [Filter Setup](Filtering) before you begin tuning your model.
Setup your required headspeed.
Configure the mixer. Confirm your commanded angle matches your actual angles.
 
## Tuning Process

* Set the D-term and FF-term to zero.
* Test fly the heli. It will be absolutely horrible at this point. The control will be very laggy and you will be chasing the heli constantly trying to get it back in position. Conduct the following test flights beginning by short test hops and check for wobbling. If none are experienced move to the next step. As the tuning increases the heli will become more controllable and you can begin to comfortably hover and   


1. Increase the P on Roll - Repeat the test flight. The heli will follow the command slightly faster. 
2. Increase the I on Roll - Repeat test flight. 
3. Increase the P on Pitch - Fly,
4. Increase the I on Pitch - Fly again. 

Repeat from 1.

* With each step on P the heli will be more responsive
* With each step of I the heli will 

### What are we looking for??
### Proportional:   
* As we increase P we are watching for signs of wobbling (control loop instability). When wobbling begins reduce the value of P and confirm the wobbling stops. Test fly and lightly 'bump test' the heli on the ground. The heli should immediately return to stable flight without any wobbling. Reduce and repeat if required. 

### Integral:
* Increasing I 





 