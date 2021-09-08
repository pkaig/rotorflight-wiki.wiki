## Rotorflight Modes

Each mode 

### ARM
Select 

### Rescue

Enable Rescue mode from the tabs. Allocate the Aux channel and range to suit.
Rescue delay configuration is through:
`rescue_collective`    - 0-1000. How fast the heli will raise in rescue mode (slow speed)
`rescue_delay`         - 0-35. This is the time delay before going to slow mode. If inverted the heli will now roll to upright. Value is in seconds *10. 20 = 2s. Setting to 35 will disable the non inverted rescue so if rescuing from inverted it will stay inverted.     
`rescue_boost`         - extra collective added to rescue_collective before delay expires (rapid mode)

#### Setup rescue
* `set rescue_delay = 0` and `set rescue_boost = 0`
* `rescue_collective = ` Try values between 400 and 600
* Fly the heli and see how fast the collective raises. This is your slow speed.   
* increase or decrease to your preference (I set this to a very slow collective upwards)
* `set rescue_delay = 10`
* `set rescue_boost` 


### Angle


### Horizon

