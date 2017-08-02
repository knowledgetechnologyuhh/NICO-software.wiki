# Installation instruction

## Cloning repository

The first step is to clone the repository. You can achieve this by using the following command:

```bash
git clone https://github.com/knowledgetechnologyuhh/NICO-software.git
``` 


## Setup api

The setup for the API consists of multiple steps. There are other python packages to be installed (i.e. pypot, pyserial) and builds made in the NICO api. To build the ROS functionality as well (running catkin_make is started in the installer) make sure that you are in a ros environment (i.e. by "source /opt/ros/indigo/setup.bash" on Ubuntu). 

The start the setup scipt with:

```bash
   source api/NICO-setup.bash
```
If there are python libraries used in the api that should be included in the setup script, add the corresponding pip install command to it or contact the current [API maintainer](team) to do so. 

## Tested on:

| Framework/Dependency | Version | Comments |  
| :--------: | :--------: | :--------: |  
| Ubuntu | 14.04 |  |  
| Python | 2.7 | Compatible with Python3 if possible |  
| PyPot | 3.0.3 | |  
| V-REP | V.3.3.0 64 bits | Being used in teaching summer semester 2016 |  
| Gazebo |  |  |  
| ROS   | Indigo |  |  

Dependencies will be updated and the API tested on the new version at the beginning of each semester. PyPot and V-REP (may be also other dependencies) may also be updated during the semester but only if the newer version solves a bug or adds a missing feature that would greatly improve usage or facilitate further development. If so update the table above and update the comments field and .