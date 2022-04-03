# Openstack Windows:


## Install KVM:

```
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager
sudo systemctl is-active libvirtd
```
![image](https://user-images.githubusercontent.com/54716786/160639234-ef2f5971-95b1-4f1e-a6cc-648532aa30e3.png)

## Add the "Mike" user to the KVM group:

```
sudo adduser mike kvm
```
![image](https://user-images.githubusercontent.com/54716786/160639419-4c85d98a-8a4a-4b23-9486-a31988a3e6f5.png)

Log out and back in again.

Then download the following:


[Windows Image](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2019)

[VIRTIO Drivers](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso)

## Creating VM

Click on File - New VM and select the Windows ISO

![image](https://user-images.githubusercontent.com/54716786/161406061-74b9924b-70c2-43d5-8b3f-95d4e2371e17.png)

Then Select ISO and then Select the Following as you go through:

* CPUS: 2
* RAM: 4096MB

![image](https://user-images.githubusercontent.com/54716786/161406110-821488f4-46e4-4f6e-a705-f3a59c8172f1.png)

Create a new Volume w/ 20-25 GB of storage:

![image](https://user-images.githubusercontent.com/54716786/161406135-6fefbe3e-65f0-4667-a76c-
5d1c07806577.png)

Check "Customize Configuration before install" and then Finish.

## Customizing VM

Create 3 Disks

- 1 VirtIO
- 2 SATA

![image](https://user-images.githubusercontent.com/54716786/161406243-b616efce-5d6f-4c2e-82b3-0feaae89a6a4.png)


### Sata 1:

![image](https://user-images.githubusercontent.com/54716786/161406273-b1ac865e-f59a-4f90-8b21-6820101c8849.png)

### SATA 2:

![image](https://user-images.githubusercontent.com/54716786/161406278-55a30dcf-8300-475d-bb57-4d4e4f21d064.png)


### NIC

![image](https://user-images.githubusercontent.com/54716786/161406286-7a6f5506-0504-483e-a873-3b6a2ebce406.png)


## Server 2019 Installer
Choose Custom installation:

The following drivers are needed

* NetKVM -> 2k19 -> amd64
* viostor -> 2k19 -> amd64
* vioscsi -> 2k19 -> amd64

Next, install Windows on Drive 0.

## Server Configuration

Complete the Following Checklist Once on the image:

### Using Sconfig:

* Set timezone to EST
* Set updates to manual

### In Powershell:

```
Enable-NetFirewallRule -name RemoteDesktop-UserMode-In-TCP
Set-ExecutionPolicy Unrestricted
```

* Goto Start->Settings
* search for Remote Desktop
* Check the box for allowing remote connections
* Find the virtio drivers drive
* Run virtio-win-gt-x64
* Install
* Run virtio-win-guest-tools
* install

Install Chrome and [Cloudbase-init](https://cloudbase.it/downloads/CloudbaseInitSetup_Stable_x64.msi)

In Cloudbase Select "Run Cloudbase-Init service as LocalSystem." And select both of the end options

## Openstack
```
openstack –-insecure image create -–disk-format raw -–min-disk 20 -–min-ram 512 -–file (image-path) win2k19
openstack --insecure server create --flavor m1.medium --image win2k19 --network sys350 --key-name sys350 winsrv19
openstack --insecure server add security group win2k19 sys350securitygroup
```
Add a floating IP in the GUI

## Get Password:

```
nova --insecure get-password "win2k19" 2>/dev/null | base64 -d | openssl rsautl -decrypt -inkey sys350.pem
```

## RDP:

Install remmina:
```
Sudo apt install remmina
```

Run and add connection Info of floating IP, username and Passwd.

![image](https://user-images.githubusercontent.com/54716786/161406678-81ef61c2-2aff-4634-8b2f-dffa60d331da.png)


## Reflection:

For this lab the main difference was that the process was not as refined as with a system like vcenter as there were components that either didn't work or needed several other third party installers to make work. While the process wasn't too difficult it was nowhere near as straightforward as with a software like vcenter.
