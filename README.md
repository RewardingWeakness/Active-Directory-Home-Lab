# Building an Active Directory Home Lab.

## Project Overview

This repository documents the design, setup, and configuration of an Active Directory (AD) home lab built with Oracle VirtualBox.

The lab follows enterprise-style Active Directory concepts aligned with the Let's Defend Active Directory training. Focusing on domain services, authentication and basic administrative tasks.

# Tools and Technologies
- Oracle VirtualBox
- Windows server
- Active Directory domain services

# Downloading and setting up Windows Server on VirtualBox

- Go to Microsoft Evalcenter and download the ISO file.
- Go to the Oracle VirtualBox and click New to add the ISO file.

 <img width="1141" height="722" alt="image" src="https://github.com/user-attachments/assets/716b7aa5-b25c-4fdf-82dd-ce994d50e144" />

- Set username and password.

 <img width="1141" height="727" alt="image" src="https://github.com/user-attachments/assets/68204916-7c9d-4c00-9ac7-9f51ce2366cc" />

- Set the memory size and storage accordingly.

 <img width="1143" height="724" alt="image" src="https://github.com/user-attachments/assets/cb21a7b6-7e0d-4da7-8154-53c8398df6a5" />

 <img width="951" height="561" alt="image" src="https://github.com/user-attachments/assets/61506438-4eb9-4ab1-a9e8-e68cb5eb8fe8" />

- Click finish, then go to the network tab in the settings. Set the network adapter settings to the internal network so that the Active Directory is assigned an IP address from the pfSense DHCP configuration.

- Launch the virtual machine.

# Installation of Windows 

- After launching the Windows server from VirtualBox, select your language and click install now.
- In the Microsoft server operating system setup window, select Windows Server 2022 Standard Evaluation (Desktop Experience), as it also involves a GUI instead of just a CLI.

 <img width="732" height="536" alt="image" src="https://github.com/user-attachments/assets/ddd6b832-992f-4a23-a8e7-388b5cd92e56" />

- Click next.
- Accept software license
- Select custom installation to format the hard drive and install it from scratch.
- Wait until the installation is complete. The VM may restart multiple times during this phase.
- After installation, set up a password.

  <img width="813" height="614" alt="image" src="https://github.com/user-attachments/assets/4bf4d4af-1c14-44a1-87ba-46516ff203f8" />

# Tips for efficient VM use

- Once the Windows server is launched in VirtualBox, go to Devices on the top bar and select "Insert Guest Additions CD image."
- Navigate to "This PC" and select "VirtualBox Guest Additions", run and install the amd64 application.
- This will make your VM run smoother.

# Configuration of Windows 

- Go to the network and Internet settings, click on Change Adapter Options.
- Right-click and select properties on the adapter.
- Double-click on Internet Protocol Version 4 (TCP/IP) and set the IP address.

  <img width="1165" height="861" alt="image" src="https://github.com/user-attachments/assets/4204c090-5bcc-4786-8b27-882b3afbbcfb" />

- Rename the PC name to an easy name that you can use.
- Restart the VM.

# Installation of Active Directory Domain Services

- Select the Add Roles and Features option.

  <img width="1169" height="850" alt="image" src="https://github.com/user-attachments/assets/dfee27f8-7eb9-4311-bf5c-5a5c8e7b5eb5" />

- Add a role-based installation

  <img width="1161" height="859" alt="image" src="https://github.com/user-attachments/assets/4d95a742-6bd9-41cb-ba1b-4a1fc4b5f359" />

- Select the server. We only have one server in our case.

  <img width="1176" height="859" alt="image" src="https://github.com/user-attachments/assets/48af920e-e911-4321-86ae-c45dfe1651f6" />
  
- In server roles, add Active Directory Domain Services
  
  <img width="1159" height="848" alt="image" src="https://github.com/user-attachments/assets/ba0b6979-764f-4746-8a4a-fd93cb25f06b" />

- Leave the other Windows configuration as the default and click install.
- After it is complete, promote the server to a domain controller

  <img width="1155" height="848" alt="image" src="https://github.com/user-attachments/assets/471abf25-9643-4f2b-8001-2516f2e28a05" />

- Add a new directory forest and add a Root domain name.

  <img width="1162" height="849" alt="image" src="https://github.com/user-attachments/assets/85282000-2b41-4da2-9e35-ec886b3c4364" />

- Click next and put in a password.
- Keep the default settings and click install.


# Creating a domain administrator account 

- Click on Start and go to Windows Administrative Tools.
- Select Active Directory Users and Computers.

  <img width="1165" height="854" alt="image" src="https://github.com/user-attachments/assets/67a248cc-91f7-4a65-8859-45a78865a9c3" />

- Right-click on the domain we created, go to new and select Organizational Unit. We are going to create an organizational unit to put our admin account in.

  <img width="1161" height="850" alt="image" src="https://github.com/user-attachments/assets/faaff3f5-d1d3-4e8c-93a7-265798edf53e" />

- Name the organization unit.
- Right-click on the organizational unit you created, go to New, and click on user to create a new user account.
- Fill in the details of the user and set a password.

 <img width="1164" height="856" alt="image" src="https://github.com/user-attachments/assets/7fbcff47-ab16-4d68-8c77-fdb23a417c27" />

- To make the user, we created a domain admin, right-click on the user, and go to properties.
- Go to the "Member Of" tab in the properties, click Add.
- In that tab, type in domain admins and click check names.

  <img width="1163" height="846" alt="image" src="https://github.com/user-attachments/assets/ebd72b69-edb0-47c5-8b56-99eef10ed637" />

- Click ok and apply the changes.
-You can use this account to log in to the Active Directory with administrator rights. 

  






