# WindTurbine Structure
_This is the core file with all the logic. It contains one private instance variable, a boolean flag which determines if the windturbine is on or off. This class also contains the setup() and loop() functions necessary for arduino's to run._

### checkStepFlag()
_This method flips the value of the boolean flag, and depending on the value of that flag, the wind turbine is turned on or turned off. The output of that is sent to the output._