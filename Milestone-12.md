# Hyper-V Linked Clones

## Image prep:


## Child Disk:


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

