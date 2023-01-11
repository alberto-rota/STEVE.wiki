![nearlab_banner](images/banner.jpg)
# STEVE - *Installation*


## Requirements
***
**Unity:** Version 20.3.21f1 

The simulator should run with no compatibility issues also on newer versions of Unity, but it has not been tested on those platforms. Therefore, using the version specified above is recommended, although it is not a strict requirement.

🌐 [Download link](https://unity3d.com/get-unity/download/archive)
***
**Ethernet Connection**

The simulator requires the connection to the dVRK ROS network. At NearLab, this connection is wired-only for security reasons: plug the ROS ethernet cable into your computer. If your computer does not have an ethernet port, you need to use a USB-to-ethernet adapter 

🌐 [Amazon link](hhttps://www.amazon.it/s?k=ethernet+usb+c&sprefix=ethern%2Caps%2C183&ref=nb_sb_ss_ts-doa-p_3_6)

***
If you plan on working only on Unity and not on the ROS side of the project, you can skip the rest of the "Requirements" section
***

**ROS:** Melodic or Noetic

The simulator has been tested with ROS *Melodic* and *Noetic*. If you need to write custom nodes, echo on topics or use the ROS command line, you need to install ROS on your computer.

🌐 [Download link](http://wiki.ros.org/noetic/Installation/Ubuntu)

**NOTE:** ROS works only on Linux
* If you have a Windows PC: [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install), a command-line only Linux environment which runs inside windows, 
* If you have a Mac: You’ll need to install a Virtual Machine, [this video](https://www.youtube.com/watch?v=Hzji7w882OY) may help you 
* If you have Linux PC: Make sure it’s 20.04 (Focal)
***
**Rosbridge Server**

Unity cannot read ROS messages by himself. In order to communicate with ROS, we need to use a *bridge* that translates ROS messages into a format that Unity can understand. The *Rosbridge package* makes this conversion possible

🌐 [Download link](http://wiki.ros.org/rosbridge_suite/Tutorials/RunningRosbridge)
***

## Installation
[Download the latest stable release](https://github.com/alberto-rota/STEVE/archive/refs/tags/v.1.1.zip) from the release page. Unzip the file and move the folder to your desired location.

Then, open Unity Hub and click on "Open" in the top right corner. Select the folder you just unzipped and click "Select Folder". The project should now appear in the "Projects" tab of Unity Hub. If it does not open automatically (check if you see a progress bar or an idling icon) double-click on it to open the project.
 