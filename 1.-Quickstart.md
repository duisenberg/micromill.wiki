To quick start and test the firmware, undefine ENDSWITCHES_ENABLED, load it to the Nano and start the
Universal G-Code Sender. In UGS settings set "Single Step Mode", "Enable status polling" and in its GRBL 
firmware settings unset "Whitespace Remover". Set the Com-Port the Nano is on and 115200 Baud. Open the 
connection, use the jog or load a file, visualize and send it, the virtual mills progress and positions 
are monitored in Machine status. For testing the firmwares STEPPER_INTERVAL may be set to 250 to run the
files commands with higher speed. 

To create a g-file, the workspace is 80x100x-20mm. See Appendix A for the supported commands.

Be sure to define ENDSWITCHES_ENABLED and reset STEPPER_INTERVAL to 1250 when connecting to a real mill. 
