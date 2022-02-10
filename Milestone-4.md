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

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%204%20Images/Manager.PNG)

Next you go to Package Manager and search available packages for "vmware" and hit the install button on Open-VM-Tools. Then we wait for the installation to finish and then the tools should be installed!

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%204%20Images/PackInstall.PNG)



## Pushing from VScode:
First you make the changes and add the changes to staged changes. This is done by hitting the plus in the top left. This stages the changes to be pushed
![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%204%20Images/img1%20stage.PNG)

Then if you hit the check it lets you commit the changes. These can then be pushed afterwards by syncing changes
![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%204%20Images/Stage.PNG)

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%204%20Images/Sync.PNG)

Then you commit and they are uploaded to github!

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%204%20Images/Pushed.PNG)

# Code Breakdown

## Json Retrieval:

```
 with open('/home/champuser/Desktop/Tech_Journal/SYS350/Milestone4/config.json', 'r') as jsonfile:
        data = json.load(jsonfile)
    print(data)
```
This piece of code is the piece that retrieves the credentials for the connection from the json file. It essentially opens the Json file with read permissions and then Loads the data located within the file for the use of the program. These can then be called by there key names for the copnenction login.

![](https://github.com/BigMike-Champ/Tech_Journal/blob/master/SEC350-Images/Milestone%204%20Images/JSOn.PNG)
 
## VM data listing:

```
si.RetrieveContent()
    datacenter = si.content.rootFolder.childEntity[0]
    vms = datacenter.vmFolder.childEntity
    vm_name=input("Enter a VM name: ")
    for i in vms:
        if vm_name in str(i.name):
            time.sleep(2)
            print(str(i.name) + "- It is there")
            print(i.guest.guestState + "- Powerstate")
            print(i.config.hardware.numCPU, "- CPUS")
            GB = (i.config.hardware.memoryMB/1000)
            print( GB , "- Memory in GB")
            print(i.summary.guest.ipAddress , "- IP")
            print("__________________")
        elif len(vm_name) == 0:
                opt4()
    Disconnect(si)
```

For this code its a little bit more complicated. Overall the code first get the child entity from the connected server(datacenter) of vmfolder.childentity, or the vms. It then checks to see if the inputted string is in the list's name variable for the machines. If it is present then the VMs information shall be retrieved with the attribute names. These names are:
- Name
- guestState
- config.hardware.numCPU
- config.hardware.memoryMB
- summary.guest.ipAddress(only work if vmware tools is installed) 

This code can be modified by removing the if statement and it will print all the information of all the VM's.

## Session Data:

```
 for session in si.content.sessionManager.sessionList:
        if session.key == si.content.sessionManager.currentSession.key:
            print(
                "Current Domain and User={0.userName}, |"
                "IP Address={0.ipAddress} |".format(session),
                "Vcenter=", vc
                )
    Disconnect(si)
```
This code here utilizes the session key to get the current session information. It takes the current session key and compares it to the list of sessions that are open and checks for the session key. Once it finds that information it carves out the IP, Domain and user from the list and the Vcenter data from the Json file.  

## Issues

My main issues were just in my inexperience with this package. I had my main trouble in getting the JSON file read as the formatting kept being an issue every time I tried to get it to work. Also getting and figuring out what info/attributes needed to be read had to be the most challenging. However once I was able to figure out what these were and the syntax it was pretty smooth sailing from that point on. The rabbit hole I went down was trying to figure out the proper way to stop the program from just listing every single name of the VM's and allow me to list only filtered ones, as this required significant cobweb removal from my brain in terms of conditionals in python.


## Source:
- https://www.vcloudnine.de/first-steps-with-python-and-pyvmomi-vsphere-sdk-for-python/
- https://github.com/vmware/pyvmomi-community-samples/tree/master/samples
- https://vthinkbeyondvm.com/pyvmomi-tutorial-how-to-get-all-the-core-vcenter-server-inventory-objects-and-play-around/
- https://programtalk.com/python-examples/pyVmomi.vim.Network/
- https://graspingtech.com/install-vmware-tools-on-pfsense/
- https://www.geeksforgeeks.org/read-json-file-using-python/
