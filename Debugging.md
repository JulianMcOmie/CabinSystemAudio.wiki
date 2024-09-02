BlackHole, Proxy Audio Device, eqMac, and other products use syslog to log debug messages in MacOS. For some reason, this did not work for me. I think it might have been because of Apple switching to unified logging. I use the os_log function now, and create the logger value in the driver initializer function (CabinEQ_Initialize).

Run the following command in terminal to see the logs in real time:

log stream --predicate 'subsystem == "audio.cabin.CabinEQ"' --info