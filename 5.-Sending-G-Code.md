GCode has to be sent line by line, the sender has to monitor the stream for "ok" or "error" before sending the next
command. (Sender Settings: Enable Single Step Mode) Also the sender should not strip whitespaces, this feature is 
available but not recommended to use. 

The UGS version used is the classic interface from nightly build of September 04,2016. The "platform" Version should
work too, since better configurable for inidividual firmware needs like customized jog commands it might be the
future version of choice, if the sender systems monitor is wide enough.

Other senders may work as well if they support single line mode.