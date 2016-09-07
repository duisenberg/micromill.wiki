The default operation is to drive the steppers into HOME positions, using the endswitches as positional reference.
Once a serial connect is detected by something received in serial, the cycle interrupts and the firmware awaits
commands. If HOMING is enabled, this cyle will not interrupt and there is no boot message until homing is done.

After initialization the firmware sends a boot message and waits for a command from serial line. Such a command has
to be terminated by NL or NLCR, the maximum length for a serial command is 80 chars. Grbl priority commands ?!~^X 
may be thrown into the stream anytime, $-commands must be in a single line, terminated by NL.

Commands are answered with "ok" or "error:[errormessage]". The errormessages may be subject of future changes. If
DEBUGs are defined, some commands produce debug output that shows up on the senders console.

By default X and Y axes do work in positive, the Z-axis works in negative space. For Z axis, a coordinate translation
is available.