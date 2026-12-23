<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
This tutorial outlines the prerequisites and installation of the open-source help desk ticketing system osTicket.<br />


<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 11</b> (25H2)

<h2>List of Prerequisites</h2>

- Create Windows 11 Virtual Machine
- Install and Enable IIS with CGI
- Install PHP Manager and Rewrite Module for IIS.
- Extract PHP into C:\PHP folder and Install "VC_redist.x86.exe"
- Install and Configure MySQL
- Install osTicket
- Manage Permissions and Extensions

<h2>Installation Steps</h2>

<h3>Step 1: Create a Windows 11 Virtual Machine in Microsoft Azure.</h3><br>
<p>A. Create Resource Group</p>
<p>
<img width="796" height="485" alt="Create Azure VM" src="https://github.com/user-attachments/assets/17e4f665-e472-49b9-8e69-73654774500f" />
</p><br><br>
<p>B. Create username and password for Virtual Machine.</p>
<img width="758" height="243" alt="user password" src="https://github.com/user-attachments/assets/48d7ede6-8100-4f9e-ae98-9e07df1b2af5" /><br><br>


<h3>Step 2: Connect to Virtual Machine via Remote Desktop Connection using public IP Address.</h3><br>

<p>A. Download <a href="https://drive.google.com/uc?export=download&id=1b3RBkXTLNGXbibeMuAynkfzdBC1NnqaD">osTicket-Installation-Files.zip</a> and extract to folder on your desktop named "osTicket-Installation-Files". </p><br>

<h3>Step 3: Install and Enable IIS with CGI.</h3><br>

<p>A. On Virtual Machine Navigate to Control Panel->Programs->Uninstall a program->"Turn Windows features on or off" and toggle Internet Information Services On.</p>
<img width="413" height="366" alt="check iis on" src="https://github.com/user-attachments/assets/90cfc495-033f-4354-a1de-b25563b6034d" /><br><br>

<p>- Within World Wide Web Services->Application Development Features toggle CGI on.</p>
<img width="414" height="365" alt="check cgi on" src="https://github.com/user-attachments/assets/6957a428-2710-4081-b749-28bf445fd453" /><br><br>

<h3>Step 4: Install PHP Manager and Rewrite Moddule in "osTicket-Installation-Files" folder.</h3><br>

<p>A. Install PHP Manager (PHPManagerForIIS_V1.5.0.msi).</p>
<img width="740" height="629" alt="install php" src="https://github.com/user-attachments/assets/07047161-ff3b-467f-b673-2963810adeb1" /><br><br>

<p>B. Install the Rewrite Module (rewrite_amd64_en-US.msi).</p>
<img width="739" height="619" alt="install rewrite" src="https://github.com/user-attachments/assets/dda5a25f-216c-4a7b-837c-056a6cccf670" /><br><br>




<h3>Step 5</h3>

<br />

