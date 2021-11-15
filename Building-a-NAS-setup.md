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
![image](https://user-images.githubusercontent.com/71113185/141853190-0af43916-8924-4643-aadb-a24f1da8a950.png)
Select the dataset you want to share. Leave all options default. It will show a prompt to ask if you want to have this service up and running every boot. It may also ask you to create an Access Control List for the share, in which case select the open preset and save.
## Setting up Windows to access data on the drive
![image](https://user-images.githubusercontent.com/71113185/141853531-aea5f904-1419-4534-9399-b6a3cf7f4c4a.png)
Go to networks in your folder application and type the IP of the NAS machine. It will ask for credentials. Use the credentials that you created when you created a new account. 
![image](https://user-images.githubusercontent.com/71113185/141853764-74bd40e1-44a0-4180-8596-0734733597f5.png)
You should now be able to go through different files on the server and upload to it as well.

## Setting up Kali to access the share
go into the terminal and type:
`mount -t cifs //<samba_name>/<share> <mount point> -o ip=<machine ip to connect to>`
This will mount to the mountpoint described here. I recommend creating a new directory to serve as a mountpoint.
Once the drive is mounted, you can then access it normally. It is also updated in real time.