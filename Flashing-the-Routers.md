If it seems like the D-Link router isn't working, even though it's in **AP 2.4GHz Mode** and is plugged into everything correctly, you probably need to reflash it.

Go to CMD.EXE and run `IPCONFIG /ALL`. Find the `Ethernet adapter Local Area Connection`, then go to the `Autoconfiguration IPv4 Address`. If it starts with 169, follow these steps. Otherwise... magic?

Navigate to `C:\Program Files (x86)\National Instruments\LabVIEW 2014\project\Bridge Configuration Utility`, then run `FRC Bridge Configuration Utility.exe`. Type in the team number (2264), and leave the WPA key blank. Click Configure, and wait for the bar to cross the screen. Reboot the robot, and hope it works!