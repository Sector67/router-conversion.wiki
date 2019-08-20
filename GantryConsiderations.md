We will be breaking some new ground getting a servo gantry machine to run under PathPilot:



If this is true (https://www.cnczone.com/forums/tormach-pathpilot-/346812-pathpilot-2-x-pathpilot-simulator-10.html):

```Just so you know, PathPilot version 2.x is now based on Linux Mint 17.3, MATE Edition (64-bit). This OS is rides on Ubuntu 14.04.5 LTS (Trusty Tahr), a derivative of Debain 8 (jessie/sid), running a Linux 4.11.9-rt7 x86_64 kernel. At it's core, PP is LinuxCNC running version 2.8.0-pre1 as of v2.16. The LinuxCNC documentation for this version can be found here.```

Then we can can use this version of path pilot with the joint-axis gantry features.

There is a lot of good information here:

https://forum.linuxcnc.org/pathpilot/34359-pathpilot-2-0-2-adding-rtlib-s

and here:

https://forum.linuxcnc.org/16-stepconf-wizard/34071-setting-up-a-gantry-with-4-joints-and-3-axes

about compiling additional components.

Next steps:

- [ ] Install the newest version of PP and confirm it has a J-A configuration
- [ ] If so, confirm the gantrykins, etc. supporting files are in the PP distribution.  If not, build them in a compatible manner (https://forum.linuxcnc.org/pathpilot/34463-compiling-full-linuxcnc-to-get-realtime-components-for-use-with-pathpilot-2), although that post mentions real time whereas newer PP versions are uspace.
- [ ] Tune the machine so that homing will work and get it working 
- [ ] Map that configuration into PP
