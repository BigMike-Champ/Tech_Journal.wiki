# Milestone 4

### The Code
https://github.com/BigMike-Champ/Tech_Journal/blob/master/SYS350/Milestone4/Menu.py

## Objective
The objective for this Milestone is to start working on automation in our environments but with Python. We will be querying our environment for different data about it in order for us to automate data collection. At the end we will have a program that will utilize the pyvmomi package in order to go through and automate certain tasks. 


## Setup

To first setup the box for the rest of the lab we had to install certain packages. These were done witj the following commands:

```
sudo apt update
sudo apt install python3-pip
pip3 install wheel
pip3 install pyvmomi
pip3 install pyvim
```

Then we installed visual studio code:
```
sudo snap install code --classic
```

## Process

First I installed Git on VScode and this would allow me to push the files out to Github. This was done by hitting the install Git button that came up in the first time running the program. I then outside VScode went to my Desktop and pulled my repo then opened VScode in that directory. 

The process for writing my code was fairly straightforward. The first thing I wrote was the menu outline, which I utilized the video shared in Devin's document for to assist in this regard. Then I went through and started to solve the Deliverables one at a time.

The first thing I wrote was a [JSON](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SYS350/Milestone4/config.json) file that had the data I wanted to call for in my program. This was learned through JSON package tutorials and how to call data from another file.

The next thing was I utilized the example code Devin provided to complete 

The next thing was figuring out how to list all the VM information that I wanted. This was learned by going through the examples, mainly quickvminfo and 




To end my testing I had to install VMWare Tools onto my pfsense box. This was done by first going to the webgui to configure and logging in.

(Image)

Next you go to Package Manager and search available packages for "vmware" and hit the install button on Open-VM-Tools.

(Image)

Then we wait for the installation to finish and then the tools should be installed!

(Image)


# Code Breakdown

## Json Retrieval

## VM data listing

## Session Data


## Issues



## Source:
https://www.vcloudnine.de/first-steps-with-python-and-pyvmomi-vsphere-sdk-for-python/
https://github.com/vmware/pyvmomi-community-samples/tree/master/samples
https://vthinkbeyondvm.com/pyvmomi-tutorial-how-to-get-all-the-core-vcenter-server-inventory-objects-and-play-around/
https://programtalk.com/python-examples/pyVmomi.vim.Network/
https://graspingtech.com/install-vmware-tools-on-pfsense/