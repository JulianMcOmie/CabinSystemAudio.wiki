BlackHole, Proxy Audio Device, eqMac, and other products use syslog to log debug messages in MacOS. For some reason, this did not work for me. I think it might have been because of Apple switching to unified logging. I switched to using OSLog, which worked, and create the logger value in the driver initializer function (CabinEQ_Initialize).

The best way to see logs is to go into the console application, search for "CabinEQ" in the top right search bar, and press start streaming. That should catch every debugging log of the driver since each message should be prepended with "CabinEQ_<function_name>:".

<img width="811" alt="image" src="https://github.com/user-attachments/assets/584a9066-cdb1-4cc4-9949-6ac0a20d02c0">


Alternatively, run the following command in terminal to see the log stream:

log stream --predicate 'subsystem == "audio.cabin.CabinEQ"' --info

<img width="1701" alt="image" src="https://github.com/user-attachments/assets/3f2c5d6c-392d-4aa5-be38-b4b6a2c05556">
