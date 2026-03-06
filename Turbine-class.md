_This class controls the speed of the arms of the turbine. This class uses the AccelStepper class, which allows for faster speeds than the standard Stepper class. There are 2 variables: currentSpeed and turbineArms. The initiateTurbine method sets the max speed of the turbineArms to 1000 steps._

### increaseSpeed()
_IncreaseSpeed method slowly speeds up the turbine by adding a constant of 50 everytime the UP button is pressed on the remote._ 
### decreaseSpeed()
_The decreaseSpeed method does quite the same only slowing down by 50 when the DOWN button is pressed._