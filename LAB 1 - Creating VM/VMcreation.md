# GOAL OF THE LAB

🥅 **Deploy a Windows VM to Azure**

🥅 **Connect and Login to VM Server**

🥅 **Stop and Delete Created VM**

## Creating a Virtual Machine in Azure

**Step 1:** Under Azure Services in the Azure Portal we can click on the Virtual Machines menu. It will open the VM page of the portal, click on create option. For now we will go with first option. We can also search for the Virtual Machine using portal's search bar.

![Virtual Machine Menu in Azure Portal](./Snaps/Screenshot%202026-11-21%20182758.png)

![Inside VM Page of Portal](./Snaps/Screenshot%202026-11-21%20183321.png)

!['Create a virtual machine hosted in Azure'](./Snaps/Screenshot%202026-11-21%20184426.png)

**Step 2:** After this we will see our main interface containing vairous tabs to configure the VM. For now we will leave most of these default but will highlight few important ones.

![Create VM Page](./Snaps/Screenshot%202026-11-21%20185517.png)

**Step 3:** We have to choose a Subscription and a resource group inside the subscription. We can choose from existing resource groups from the subscription or create a new one.
![Subscription and Resource group VM](./Snaps/Screenshot%202026-11-21%20185911.png)

**Step 4:** In the instance details section, we name the VM and choose a region with the Availablity Options. In the availablity options we will have 3 options:

- No infrastructure redudancy required

- Availability Zones (We will choose this for this Lab)

- Virtual Scale Set

- Availability Set

![VM Availibility Options](./Snaps/Screenshot%202026-11-21%20191131.png)

**Step 5:** Next we choose a security type which configues VM secure. There are 3 types along with some extra config option:

- Standard

- Trusted Launch Virtual Machine (We will choose this for this Lab)

- Confidential Virtual Machine

![Security Type in VM](./Snaps/Screenshot%202026-11-21%20191331.png)
![Security Type in VM](./Snaps/Screenshot%202026-11-21%20191348.png)

**Step 6:** After this we choose a OS image. Azure already gives options to choose from or we can use our own custom image. Here we also select VM architecture.
![VM Image and Architecture](./Snaps/Screenshot%202026-11-21%20192025.png)

**Step 7:** Choose the VM size by referring to VM size table which can be opened by clicking 'See all sizes' and we can even further customize the core. We choose a simple D series for our mini lab.
![VM Size](./Snaps/Screenshot%202026-11-21%20192617.png)

**Step 8:** Create a admin username and password for VM to login
![VM Admin Account](./Snaps/Screenshot%202026-11-21%20193033.png)

**Step 9:** We need to setup a port for internet access to VM. As this is a test lab we will go with RDP (3389) which will enable us to acess the VM using RDP protocol but this should not be done with production projects as this will allow all IPs to access our VM. We have other ports as well like HTTPS (443), HTTP (80), SSH (22).
![Ports VM](./Snaps/Screenshot%202026-11-21%20193721.png)

**Step 10:** Change tab to Disks where we can configure our VM storage. For this lab we are going to leave as it is. But we can select Disk types and size or additinal data disk.
![Disks Size VM](./Snaps/Screenshot%202026-12-26%20102533.png)
![Disks Size VM](./Snaps/Screenshot%202026-12-26%20102540.png)

**Step 11:** Now change the tab to Networking. A VM must be part of a virtual network. As we did not create any vitrual network Azure gives a virtual network from the selected regions.We have options to config subnet and public IP.
![VM Network](./Snaps/Screenshot%202026-11-21%20194958.png)

**Step 10:** We will keep rest of the things as it is and do a review and create. It will take few mins to deploy. Some other resouces required to run the VM will also be created automatically.

![Review details VM creation](./Snaps/Screenshot%202026-11-21%20195527.png)
![VM creation](./Snaps/Screenshot%202026-11-21%20195553.png)
![VM Created](./Snaps/Screenshot%202026-11-21%20195850.png)

## Connecting to created Virtual Machine

**Step 1:** Open the created VM by clicking on Resources and click on Connect.
![Connect VmM](./Snaps/Screenshot%202026-12-26%20104128.png)
![Connect VmM](./Snaps/Screenshot%202026-12-26%20104325.png)

**Step 2:** We need to have remote desktop ready on our local machine which is bulilt in by Windows. Download the RDP file shown on Azure Portal. Alternavtive if RDP missing on local machine is to install Windows App.
![RDP File Download](./Snaps/Screenshot%202026-12-26%20104951.png)

**Step 3:** After downloading the RDP file double click and it will automatically open in RDP session and will prompt to enter the set password. After entering the credentials we now are inside our created windows server on Azure VM.
![Connecting via RDP](./Snaps/Screenshot%202026-12-26%20110336.png)
![Connecting via RDP](./Snaps/Screenshot%202026-12-26%20110420.png)

## Stopping and Deleting Created VM

**Step 1:** Go to creatd VM menu and there we can find an option to Stop the VM. This stops the VM and does not cost us.
![Stop the VM](./Snaps/Screenshot%202026-12-26%20111028.png)

**Step 2:** To delete the VM, click on delete option on the same tab line of VM menu. By default it will delete the disk on which the VM was created but we can also delete the associated resources if not used anymore.
![Delete the VM](./Snaps/Screenshot%202026-12-26%20111423.png)

------------------------------------------------------------------- END OF THE LAB 👨🏻‍💻
