
> [!NOTE]  
> The wiki is yet to be completed. **Please feel free to add content and [collaborate](How-to-collaborate)**. 

Thanks for buying your HackRF+PortaPack device. _That_ is what I would say if I was actually the one selling them as the intro line for the documentation, but I am not. I am just trying to document the great work of a lot of people involved in this project, listed [here](https://github.com/eried/portapack-mayhem/blob/c9eb2b16ca1b8cc50935c1b72af8f5438f582268/firmware/application/apps/ui_about_simple.cpp#L19).

The following documentation is split in two parts. The User manual intends to emulate a typical instruction manual for the end user, while the Developer manual documents all the apis available in order to write custom apps.

**If your device wont boot, please view this [troubleshooting guide](https://github.com/eried/portapack-mayhem/wiki/Won't-boot).**

Enjoy!


---
User FAQ:
- Q: My device `never boot`/ `white screen`/ `black screen` after `upgrade firmware`/ `reset`/ `coin battery dead`/ `took out sdcard`.  
  > A: Check [Won't boot](Won't-boot) and [Config Menu](Config-Menu)  
- Q: Something is `abnormal`/ `crashed`/ `not working`/ `behaving unexpected`/ `Guru Meditation`
  > A: Try [Completely reset](Completely-reset), if not helps, try [Updating the Xilinx CPLD on hackrf board](Updating-the-Xilinx-CPLD-on-hackrf-board), if still not helps, [report an issue on GitHub](https://github.com/portapack-mayhem/mayhem-firmware/issues/new/choose).  
- Q: `no splash screen displayed`/`No time & date displayed`/ `touchscreen not working`/ `status bar icon disappeared`/ `backlight timeout abnormal`/ `encoder dial abnormal`  
  > A: It's an option in settings, go check settings.  
- Q: It says `xxx missing`/ `can't find xxx`/ `xxx read error`/ `xxx is outdated`/ `apps are missing`/ `can't see xxx`  
  > A: Make sure you correctly put the sdcard contents matching your firmware version.    
- Q: There's an unexpected spike on my waterfall/ IQ/ spectrum  
  > A: It's either a [DC offset](https://hackrf.readthedocs.io/en/latest/faq.html#what-is-the-big-spike-in-the-center-of-my-received-spectrum) or noise from power. For noise you can try to use inner battery to reduce. For DC offset you can do nothing with it.

_______________________
> [!IMPORTANT]  
> This is a public wiki. *Everything* you write here will be public and *everyone* can see it. So please don't take your personal notes here.