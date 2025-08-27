![image](https://github.com/user-attachments/assets/825f97d3-91e6-4be2-8faa-86842daaa297)
<h1>Configuring a virtual machine and remote desktop (Azure)</h1>
This tutorial outlines the implementation of Azure Virtual Machines and remote desktop.<br />



<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop


<h2>Operating Systems Used </h2>

- Windows Server 2022
- Windows 10 



<h2>Deployment and Configuration Steps</h2>
<h2>CREATING VIRTUAL MACHINE</h2>


1. Visit Azure
- Go to azure.microsoft.com.

2. Sign Up for a Free Account (Alternatively create a pay as you go)
- Sign up for a free 30-day subscription.
- Create a username and password for your tenant.
- Access the portal anytime at portal.azure.com using your credentials.
![image](https://github.com/user-attachments/assets/449c428d-31fe-4165-a9ad-e748004cebfa)





3. Create a Resource Group
- In the search bar, type "Resource Groups" and click on "Create Resource Group".
![image](https://github.com/user-attachments/assets/802fd28a-9653-4c89-a960-e3a38776403a)

- Enter a name for your resource group.
- Under "Resource Details," choose your desired region.
- Click "Review + Create." After validation, click "Create" to set up the resource group.
![image](https://github.com/user-attachments/assets/ebde1634-59ab-494a-8f84-834dba10ebc1)




4. Create a Virtual Machine
- In the search bar, type "Virtual Machines."
![image](https://github.com/user-attachments/assets/5b606eff-b13b-4f37-9bf8-520eb444626e)


- Click "Create," then select "Azure Virtual Machine."



- In the creation form:
- Select your Azure Subscription and the Resource Group you just created.
- Name your Virtual Machine.
- Choose the same region as your resource group.
![image](https://github.com/user-attachments/assets/f19491a0-21ba-4282-92c4-d593c2e6e8f8)


- Select your desired Operating System under "Image."(windows 10 pro)
- (At this point, I switch to my other virtual machine and resource group thats already created, as the image is unable to populate here)
- Pick the desired Size for your virtual CPU.(Standard D2s_v3 - 2 vcpus, 8 GiB memory)
![image](https://github.com/user-attachments/assets/99d16b68-5ec2-4a33-b28b-325fafed8320)


- Create a username and password for the Administrator account.
- Check the licensing box.
Click "Review + Create." After validation, click "Create." This may take a few minutes.
![image](https://github.com/user-attachments/assets/ea61ad52-1e82-40d4-8164-adc5f26eff43)



Congratulations on creating your Virtual Machine!

 
 <h2>Remote access</h2>


1. Access Your Virtual Machine
- In the search bar, type "Virtual Machines" or find it under the "Azure Services" tab.
- Click on the name of the VM you created to access the overview page.
- Note the Public IP Address displayed.
![image](https://github.com/user-attachments/assets/8f755892-3ca2-47b8-9b88-591598dc0881)






2. For Windows Users
- Open the Start menu and type "Remote Desktop."
- Paste or type the public IP address into the Remote Desktop Connection window where it says "computer".

- Enter the username and password you created for the VM.
- If you receive a warning about security, click Yes to proceed.
- Your Virtual Machine should load; enter your username and password when prompted.
- Connecting to Your VM
![image](https://github.com/user-attachments/assets/4860d276-db2c-4de3-a870-1e1ea34048b4)



3. For Mac Users
- Download "windows app" from the App Store (it's free).
![image](https://github.com/user-attachments/assets/a32896d2-e4bc-4982-944e-129bc2072fb3)



- Open the app and click the + sign to Add PC.
![image](https://github.com/user-attachments/assets/a950947a-cc2d-404c-bb54-a1df316fdf06)


- Enter the public IP address under "PC Name."
![image](https://github.com/user-attachments/assets/1a590e46-5b68-4deb-bc01-5dbef5247a95)




- Under "Saved PC," enter the VM's username and password.
- Click continue.
![image](https://github.com/user-attachments/assets/c2915a76-ac12-4264-b496-b6aa5d86b2ab)


4. Connecting to Your VM
![image](https://github.com/user-attachments/assets/6773ccfd-31b0-40eb-bd90-161b7e6e8820)


<h2>Deleting Your Virtual Machine</h2>

1. To delete your VM and associated resources:
- Go back to the Azure portal.
![image](https://github.com/user-attachments/assets/ac3ccf7a-f00e-4d23-9fa1-280e0c5aada5)


- Navigate to your Resource Group.
- Delete the resource group and any related folders (e.g., NetworkWatcherRG).
(RG-network-activitie)
![image](https://github.com/user-attachments/assets/9bc48f9c-f3d7-470d-81b6-100c13dd582b)



And that's it! You've successfully created, accessed, and deleted a Virtual Machine on Azure.
