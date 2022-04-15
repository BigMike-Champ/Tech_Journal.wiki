# Hyper-V Linked Clones

## Image prep:

1. Download ISO in this labs case an Ubuntu IsO

2. Create a VM with 1 processor 2 GB of ram and add it to the WAN network.

3. Power it on

4. Remotely connect into the VM 

5. Wget the following [file](https://github.com/gmcyber/480share/blob/master/hyperv-ubuntu-sealer.sh) and run it. This sysprep your vm image for the following steps.

6. Remove the above file and then shutdown the Ubuntu image which can now serve as the base image.

7. Next in the WAC make a check point of the powered off vm by selecting the VM, drop it down and then select New Checkpoint, Name it base

![image](https://user-images.githubusercontent.com/54716786/163626393-f2605fbf-12cd-4f1b-8a7d-0293a935bcb9.png)

8. Next you want to hunt down the new vhdx file and set it to read only in properties

![image](https://user-images.githubusercontent.com/54716786/163626445-d7619222-f7d9-414a-9aae-b980d5bcd69a.png)


## Child Disk:

1. Go to Hyper V manager

2. Select actions, New hard disk, VHDX selection, Differencing, name of vm, new folder, Location of parent is the vhdx file for base vm. View summary and finish

![image](https://user-images.githubusercontent.com/54716786/163626918-c792e8fd-fbb7-4959-8e90-8c8f62b7e214.png)


3. The Vm should be only MB in size and you can create a new vm with this disk

![image](https://user-images.githubusercontent.com/54716786/163627023-235355df-00c0-461b-8798-17db4b58f08f.png)

4. Power on the VM!


## Hyper V One-Liners:

In order to stop a VM:

`Stop-VM -Name "vm name"`

In order to create a New Checkpoint(snapshot):

`Get-VM -Name "vm name" | Checkpoint-VM -SnapshotName "snapshotname"`

To start a VM:

`Start-VM -Name "vm name`

To change a VM's Network Adapter network:

`Connect-VMNetworkAdapter -VMName "vm name" -SwitchName "switch network name"`

Creating a Child Disk:

`New-VHD -ParentPath "absolute path to parent disk file" -Path "absolute path to new child hard disk file"`

Making a Linked Clone:

`New-VM -VHDPath "absolute path to new child hard disk file" -Name "vm name" -MemoryStartupBytes "memoryMB" -Generation "1 or 2" -SwitchName "switch network name"`


## Summary:

In this lab we used Hyper-V to make a few Linked Clones both in the powershell application and through the GUI.  What was interesting was that making the clones via the command line in powershell was much more flushed out than the PYvmomi command line. Also the Gui was not straight forward while the command line once the initial microsoft confusing documentation was figured out was much easier and efficient.  