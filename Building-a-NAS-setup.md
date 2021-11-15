For this project we will be using TrueNAS (Formerly known as FreeNAS). 
Download the ISO from here:
https://www.truenas.com/download-truenas-core/

## To setup the NAS VM:
Build a VM on VMWare with the downloaded ISO. It would be helpful if all the VMs are on the same virtual network. 
Please follow minimum requirements for your version.
You will need two drives in the VM, one to boot off of and one to actually store data on. 
Hit enter to boot the installer; then select install.
Select the drive you need to install trueNAS on. This is NOT the drive that will store your data.
Set password.
Restart the machine.

Select boot.
It is now up and running.

## Configuring TrueNAS
Go to the IP address of the TrueNAS machine through a web browser on a VM on the same network. I used Kali but you can also choose to use the Windows VM.

Login with root and the password you setup.

Just because you have connected a virtual disk to the machine does not mean that TrueNAS knows what to do with it. You will have to create a new pool to be able to use it.
Go to the Storage tab in the UI and select pools. From there click on add.
![image](https://user-images.githubusercontent.com/71113185/141852483-c83af6fb-f8c9-47a8-869d-76121124f536.png)
Select the disk you want to add to the pool. In this case you should only see one or two drives. Give the pool a name and create the pool.
![image](https://user-images.githubusercontent.com/71113185/141852670-496de008-f433-4259-b0f2-7bc775a10724.png)
Click on the three dots at the end of the listing and select add dataset.
Give the dataset a name and leave all other options at default.

Create another user through the UI. (Microsoft account, everything else can be default)
### To make the data shareable:
Go to sharing in the UI and select windows share (SMB).
The reason why we are choosing SMB here is because we have a windows workstation connected to the virtual network as well.