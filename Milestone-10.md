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