# Obsolete Information

We are retiring the Wiki in favor of a collection of MD files. Please treat everything in the Wiki as historical, and use [the main README.md](https://github.com/bjoerngiesler/BBDroids/blob/main/README.md) as your starting point.

***


Welcome to the Wiki for the Bavarian Builders' BBDroids project! Here we collect documentation about the software we are using to run our droids and remote controls. As the software progresses, the Wiki will be updated; we try to keep it up to date. When in doubt, the source is the reference though 😄 

I hope I'm not making things too complicated, but here's the thing: We intend to support different droids with the software, electronics, and this Wiki, although at the moment most people are perusing it for D-Ov2Evo. Therefore here is an overview over the structure, with links to the individual pages.

# These Are Not Beginner Projects.

**WE MEAN IT.** 

D-O is small and cute but is not an easy build by any means, although we're trying to make it a lot easier. You need at least:

* (A friend with) A well calibrated printer capable of printing at least LW-PLA, PLA+ and TPU, although a printer with an enclosure is highly recommended so you can print ABS or ASA.
* Some soldering skills. Our electronics come pre-soldered with the SMD parts but you will need to solder some through hole components. Issues caused by bad solder connections are very hard to debug remotely. [Adafruit has an excellent soldering tutorial.](https://learn.adafruit.com/adafruit-guide-excellent-soldering)
* Basic skills with a multimeter, for checking connections ("buzzing through") and measuring voltages, resistance and currents.
* Some skills in flashing and testing Arduino code (BTW we use [PlatformIO](https://platformio.org) for most of our development).
* A lot of patience and frustration tolerance testing and tuning your droid. The path is hard but the reward is great.

The reason why we write the above is that this is a project run by two people, who both have demanding long hour day jobs and sometimes like to tinker on non-D-O things. We will often not be able to offer immediate support, and it is harder for us to support electric issues that cannot be diagnosed in software. So it's a good idea to try take things slow, be well prepared, and try to diagnose yourself as much as you can. 

# How To Get Help
1. Make sure you have read the [FAQ Page](https://github.com/bjoerngiesler/BBDroids/wiki/26-D%E2%80%90Ov2Evo:-Caveats-and--FAQ-%E2%80%90-READ-THIS).
2. Make sure you have read through all of the relevant documentation here.
3. Make sure you have run whatever goes wrong with your droid with the [serial console](https://github.com/bjoerngiesler/BBDroids/wiki/02-General:-Using-Droid-and-Remote-Software#console) connected, and checked the output and messages there. They often have precise info on what's going wrong (although it's not always easy to understand).
4. Join the [Bavarian Builders' Discord](https://discord.gg/wAAEFpsfps) and ask for help in the discussion groups there, but please do so **only after you've followed steps 1-3 above**. Well do join the group regardless :-) but do steps 1-3 before asking for help.

# General Info
* [Building and Installing the Software](https://github.com/bjoerngiesler/BBDroids/wiki/01-General:-Building-and-installing-the-software) - Please refer to this for the tools you need to build the BBDroids software, and flash it on the remotes and the droids.
* [Using Droid and Remote Software](https://github.com/bjoerngiesler/BBDroids/wiki/02-General:-Using-Droid-and-Remote-Software) - this introduces concepts all the BBDroids software relies on: serial and wifi consoles, running / stopping subsystems, system status, parameters, persistent storage, ...

# Remote Controls
* [Remote Control Summary](https://github.com/bjoerngiesler/BBDroids/wiki/10-Remotes:-Summary) - Introduces some core concepts about our remote controls that will help you understand how they operate.
* [Building the Remote Controls](https://github.com/bjoerngiesler/BBDroids/wiki/11-Remotes:-Building-the-Hardware) - describes how to build and test the RC hardware.
* [Remote Control Usage](https://github.com/bjoerngiesler/BBDroids/wiki/12-Remotes:-Usage) - has usage instructions for the Remote Controls.
* [Remote Control Protocol and API Reference](https://github.com/bjoerngiesler/BBDroids/wiki/19-Remotes:-Communication-Protocol-and-Software-API-Reference) - has information for developers on how to use our remotes for your own droids.

# The D-Ov2Evo Droid
* [D-Ov2Evo Summary](https://github.com/bjoerngiesler/BBDroids/wiki/20-D%E2%80%90Ov2Evo:-Summary) - has the BOM, documentation collection etc. for the D-Ov2Evo droid.
* [D-Ov2Evo Power and Main Board Build Instructions](https://github.com/bjoerngiesler/BBDroids/wiki/21-D%E2%80%90Ov2Evo:-Power-and-Main-PCBs-Build-Instructions) - has instructions how to build the electronics for D-Ov2Evo (which are the same as the electronics for BB8 and likely other droids later).
* [D-Ov2Evo Hardware Build Instructions](https://github.com/bjoerngiesler/BBDroids/wiki/22-D%E2%80%90Ov2Evo:-Hardware-Build-Step%E2%80%90By%E2%80%90Step-Instructions) - tells you where to find step-by-step instructions on how to build the (3D printed) hardware for the D-Ov2Evo droid.
* [D-Ov2Evo Motion Tuning](https://github.com/bjoerngiesler/BBDroids/wiki/23-D%E2%80%90Ov2Evo:-Tuning-and-Parametrization) - tells you how to make your D-O droid behave exactly the way you want it to.
* [D-Ov2Evo Sounds](https://github.com/bjoerngiesler/BBDroids/wiki/24-D%E2%80%90Ov2Evo:-Sounds) - contains an overview over the SD card structure and how D-O looks for sounds to play.
* [D-Ov2Evo Usage](https://github.com/bjoerngiesler/BBDroids/wiki/25-D%E2%80%90Ov2Evo:-Usage) - tells you how to drive and operate your droid.
* [D-Ov2Evo Caveats and FAQ](https://github.com/bjoerngiesler/BBDroids/wiki/26-D%E2%80%90Ov2Evo:-Caveats-and--FAQ-%E2%80%90-READ-THIS) - is **ESSENTIAL READING** before you operate your droid, because it contains a list of what-could-possibly-go-wrong, and a list of problems others have had before you.
* [D-Ov2Evo Electronics Reference](https://github.com/bjoerngiesler/BBDroids/wiki/28-D%E2%80%90Ov2Evo:-Electronics-Reference) - has all the details on cabling, pin connections, cable colors, etc.
* [D-Ov2Evo Control Concept Reference](https://github.com/bjoerngiesler/BBDroids/wiki/29-D%E2%80%90Ov2Evo:-Control-Concept-Reference) - has the details on which parameters affect D-O's motion in which way.

# Calibration (should you need it)
* [Encoder Motor Calibration](https://github.com/bjoerngiesler/BBDroids/wiki/81-Calibration:-Encoder-motor-calibration) - We consequently use encoder motors and velocity control, which requires some calibration to set up. This has a step-by-step guide on how to obtain good control parameters.

# Using This Software to Run Your Own Droid
* [Writing LibBB Applications](https://github.com/bjoerngiesler/BBDroids/wiki/91-LibBB-Applications-%E2%80%90-Writing-Your-Own-Droid-Code)

# Other Stuff
* [Papers and Links](https://github.com/bjoerngiesler/BBDroids/wiki/99-Papers-and-Links)