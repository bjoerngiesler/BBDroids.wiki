Welcome to the BBDroids wiki! Please use the index on the right to navigate.

## Getting Started

## Building the Software

### Installing PlatformIO and VS Code

Although the BBDroids software package is using the Arduino framework, it is not built using the Arduino build environment but instead is using PlatformIO and Visual Studio Code. The reason for this is that PlatformIO will automatically install all required code and libraries on a per-project basis into a sandbox environment, without interfering with other projects which might use other libraries. This is really the only manageable way of distributing larger Arduino packages.

Although like any new tool, this may look like a daunting task, it is really quite simple. To install, there are really only two easy steps:
1. Install Visual Studio Code itself
2. Install the PlatformIO extension for Visual Studio Code.

Links and further instructions to do this are given on the [PlatformIO installation page for Virtual Studio Code](https://platformio.org/install/ide?install=vscode).