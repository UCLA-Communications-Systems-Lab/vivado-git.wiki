# Vivado Setup:

* Go to this link:
  * https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vivado-design-tools/2020-1.html

* Scroll down to "Vivado Design Suite - HLx Editions - 2020.1  Full Product Installation"
  * **Make sure it is the "Full Product" Version, not "Updater"**
* Choose the self extracting web installer for windows.
* Run the installation, make sure you select the full package when installing (vitis, and software development tools while you're at it).

# Vivado-Git Installation:
 * I (Chester) use Vivado-git to version control my source files without messing up vivado's file structure. It's not required but I highly recommend getting familiar with git and using this, it is similar to how industry develops FPGA projects and has saved me a lot when trying to revert changes. To install it follow the "installation" part of the readme here: [https://github.com/UCLA-Communications-Systems-Lab/vivado-git](https://github.com/UCLA-Communications-Systems-Lab/vivado-git)

# Vivado Intro:
### Simulation:
* When you open vivado it will present you with three options:
  * Create Project
  * Open Project
  * Open Example Project
* You can click any of these, but an example project could let you figure out the environment
* To simulate things (what we will do most of the time in development, press this button:

![Simulation Button](https://i.imgur.com/wD7wvyr.png)

* This will open up your standard waveforms, similar to whats possible in almost all HDL IDEs

### Sources Window:
 * Vivado displays sources like this:

![Source Heirarchy](https://i.imgur.com/v66vJZm.png)

 * The top level files instantiate the nested ones, it looks confusing at first but its pretty simple once you interact with it a bit.
 * If you Right click > "Set Used In" You can select simulation or synthesis, this is how you create testbenches by making them only used in simulation.


