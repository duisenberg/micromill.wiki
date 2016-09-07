In program header all machine dependent defines are set. These may need attention, depending on where the steppers 
are connected and what features are used. The main interrupt routine monitors the endswitches, drives the motors
and grabs bytes from serial stream. It is initialized in setup. The loop then controls the HOMING cycle and 
executes the serial commands once such a command is available.

The command execution function parses the command line, executes the parsed G/M-codes and returns sending a result 
string to the serial line that is ok or error. 

For the machine parameters a semipermanent parameter storage in eeprom is not supported yet, neither a storage
of current position or target. This may change in future versions. 

For the timed interrupt TimerOne library is used. The original concept included an I2C OLED display but this had
to go because it needed too much memory and time. 