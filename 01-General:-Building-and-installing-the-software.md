## Download and Build the Software

### Installing PlatformIO, VS Code and Git

Although the BBDroids software package is using the Arduino framework, it is not built using the Arduino build environment but instead is using PlatformIO and Visual Studio Code. The reason for this is that PlatformIO will automatically install all required code and libraries on a per-project basis into a sandbox environment, without interfering with other projects which might use other libraries. This is really the only manageable way of distributing larger Arduino packages.

Although like any new tool, this may look like a daunting task, it is really quite simple. To install, there are really only two easy steps:
1. Install Visual Studio Code itself
2. Install the PlatformIO extension for Visual Studio Code.
How to do this is described on the [PlatformIO installation page for Virtual Studio Code](https://platformio.org/install/ide?install=vscode) - please follow that guide!

You also want to install a **Git client**. Git is a very popular source code management system. We use it to manage our code, and PlatformIO uses it to pull the various libraries it needs from Github. [Please download a Git client for your operating system here.](https://git-scm.com/downloads)

### Download the Remote and Droid Software

You are already on the right page! Please click on the green "Code" button above, then use the "Clone HTTPS" option at the top of the menu that pops up. Copy the URL you find there.

<center>
	<img src="https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/Common/Github-Download-Software.png" width="500" />
</center>

Now open Visual Studio Code. It presents you with a window that contains a start menu. Choose the "Clone Git Repository" option and paste the URL you just copied from Github.

<center>
	<img src="https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/Common/VSCode-Clone-Git-Repo.png" width="500" />
</center>

Visual Studio Code prompts you for a directory to clone the repository into. Create a new empty directory somewhere you want the BBDroids code to live. VS Code will now pull the contents from Github into that directory.

At the end of the pull, VS Code will ask you if you want to open the downloaded repository. **Answer "No" or "Cancel"**, because our repository contains different projects that we need to open one by one.

Instead, use the start menu's "Open" command to open the folder of the project you want to build, for example `NewDODroid` for D-O. **Yes, you will open a folder here, not a file, which is confusing; just select the folder and click "Open".**

<center>
	<img src="https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/Common/VSCode-Open.png" width="500" />
</center>

### Build and Upload the Remote software

**Note** Build the remotes first - see [https://github.com/bjoerngiesler/BBDroids/wiki/11-Remotes:-Building-the-Hardware](https://github.com/bjoerngiesler/BBDroids/wiki/11-Remotes:-Building-the-Hardware)

The remote software lives in its own repository now, [BBRemotes](https://github.com/bjoerngiesler/BBRemotes). Download it the same way as described above: on the BBRemotes page, click the green "Code" button, copy the HTTPS URL, and use "Clone Git Repository" in VS Code. Put it in its own folder, next to the BBDroids one.

Visual Studio Code's menu bar has the option "Open Folder" in the File menu. Use that option to open the `apps/MonacoRemotes` folder inside BBRemotes.

PlatformIO will now present you with a couple of windows in the bottom right corner doing its thing initializing the environment and getting everything ready. Give it a bit. Once it is done, click on the drop-down arrow on the build menu in the upper right corner and choose the "Build" option.

<center>
	<img src="https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/Common/VSCode-Build.png" width="300" />
</center>

This will build the software for the remotes. So get your remotes ready and connect the first one to your computer using USB.

#### Newer-generation ESP32s

Select "Upload" from the same menu you just selected "Build" from. This should upload the software. If you're getting an error message saying "no reply on serial port" or somesuch, you likely have an older generation ESP32, so follow the steps outlined in the next section.

#### Older-generation ESP32s
Before you upload the software, you need to get the ESP32 microcontroller on the remote into bootloader mode. You do this by
1. pushing and hold down the tiny button to the *right* of the USB connector on the ESP32 microcontroller (this is the *Bootloader* button),
2. pushing and releasing the tiny button to the *left* of the USB connector (this is the *Reset* button),
3. releasing the Bootloader button to the right of the USB connector.

Now the microcontroller is in bootloader mode, select "Upload" from the same menu you just selected "Build" from. This should upload the software to the remote. If you're getting an error message saying "no reply on serial port" or somesuch, your microcontroller is not in bootloader mode, so do the dance with the buttons once more. They're tiny but clicky, you can feel when you're pressing them down correctly.

Now repeat the process with the second remote. Both remotes get the same software; each one detects by itself whether it is the left or the right one.

The display on the left remote has its own software. Open the `apps/MonacoRemotes/display` folder and upload it the same way, with the display connected.

Congratulations, you've built and flashed the software for the remotes! Before you can pair them with a droid, set a password on the left remote (Remotes... > Password...). See the [Monaco Remotes README](https://github.com/bjoerngiesler/BBRemotes/blob/main/apps/MonacoRemotes/README.md) for setting up the right remote and pairing.

### Build and Upload the D-O software (or any droid software)

**Note** Build the D-O mainboard first -- see [https://github.com/bjoerngiesler/BBDroids/wiki/21-D%E2%80%90Ov2Evo:-Power-and-Main-PCBs-Build-Instructions](https://github.com/bjoerngiesler/BBDroids/wiki/21-D%E2%80%90Ov2Evo:-Power-and-Main-PCBs-Build-Instructions)

Visual Studio Code's menu bar has the option "Open Folder" in the File menu. Use that option to open the `NewDODroid` folder.

**Before the first build, create the password file.** The droid only pairs with remotes (and Monaco Deck) that use the same password. In VS Code, choose File → New File, type your droid password on the first line, and save the file as `bbr_password.txt` in the `NewDODroid` folder, right next to `platformio.ini`. Use the same password you set on the remotes. Without this file, the build stops with a message telling you so. Don't share this file; Git ignores it, so it isn't uploaded anywhere.

Once VS Code is done initializing everything, connect the droid's MKR Wifi 1010 controller to the computer via USB cable, and use the "Upload" option in the drop-down menu on the top right to build and upload the software to the microcontroller.

**Uploading new software erases the droid's pairing and any parameters you saved.** Afterwards, pair the remotes with the droid again, and set your parameters again if you had changed them.

More about the D-O software is in the [NewDODroid README](https://github.com/bjoerngiesler/BBDroids/blob/main/NewDODroid/README.md).

### Build and Upload the Aerial software 

Open the `Utilities/AntennaI2CServer` folder in the File menu. Once it's done initializing everything, connect the QtPy microcontroller to the computer via USB cable, and use the "Upload" option in the drop-down menu on the top right to build and upload the software to the microcontroller.

### When the Software has Changed...

The VS Code window integrates with Git as the source code control system. Any time the software has changed (we publish updates and release notes on Facebook), and for BBRemotes as well, click on the version control logo (couple of circles connected with angled lines) on the left, then on the three dots in the Source Code Management line, then on "Pull". Please see the (German-language, sorry) screenshot below.

<center>
	<img src="https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/Common/VSCode-Git-Pull.png" width="400" />
</center>
