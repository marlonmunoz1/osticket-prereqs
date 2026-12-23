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

<h3>Step 4: Install PHP Manager and Rewrite Moddule.</h3><br>

<p>A. Install PHP Manager (PHPManagerForIIS_V1.5.0.msi) in "osTicket-Installation-Files" folder.</p>
<img width="740" height="629" alt="install php" src="https://github.com/user-attachments/assets/07047161-ff3b-467f-b673-2963810adeb1" /><br><br>

<p>B. Install the Rewrite Module (rewrite_amd64_en-US.msi) in "osTicket-Installation-Files" folder.</p>
<img width="739" height="619" alt="install rewrite" src="https://github.com/user-attachments/assets/dda5a25f-216c-4a7b-837c-056a6cccf670" /><br><br>


<p>C. Create PHP Folder in C: Drive.</p>
<img width="681" height="618" alt="php folder c drive" src="https://github.com/user-attachments/assets/201249a0-6b0c-4559-baa8-a91178089dca" /><br><br>

<p>D.In "osTicket-Installation-Files" folder, Extract "php-7.3.8-nts-Win32-VC15-x86.zip" into "C:\PHP" folder.</p>
<img width="564" height="310" alt="extract php to c drive folder" src="https://github.com/user-attachments/assets/7a8f8d58-2d47-478f-996d-d13456ceb76e" /><img width="610" height="444" alt="extract to c folder 2" src="https://github.com/user-attachments/assets/a7f68764-be1e-4759-91a6-abfcf2b10da0" /><br><br>


<h3>Step 5: Install "VC_redist.x86.exe" and MySQL.</h3><br>

<p>A. Install "VC_redist.x86.exe" in "osTicket-Installation-Files" folder.</p>
<img width="704" height="414" alt="install redist" src="https://github.com/user-attachments/assets/609eff8b-99f7-4ba3-91a1-af61d6dac23d" /><br><br>
<p>B. Install "MySQL 5.5.62" in "osTicket-Installation-Files" folder.</p><img width="698" height="359" alt="install mysql" src="https://github.com/user-attachments/assets/af26225c-ec46-42c8-be90-4e8f13935c35" /><br><br>

<p>C. Launch MySQL Configuration Wizard and choose Standard Configuration.</p>
<img width="489" height="369" alt="standard config" src="https://github.com/user-attachments/assets/f0a87051-51df-40e1-bf5c-ed52f8dbb18b" /><br><br>

<p>D. Create username and password in Security settings. </p>
<img width="493" height="375" alt="create root password" src="https://github.com/user-attachments/assets/a9467ed2-cfc7-4ff5-afbd-9379cc298746" /><br><br>

<h3>Step 6: Register PHP in IIS.</h3><br>

<p>A. Open IIS as Administrator.</p>

<p>B. Register PHP from within IIS, click PHP Manager-> Register new PHP Version. Then click -> C:\PHP\php-cgi.exe.</p>
<img width="502" height="213" alt="register php app" src="https://github.com/user-attachments/assets/ca26b166-bc81-4938-a750-bd17b818c544" /><br><br>

<p>C.Reload IIS (click Stop and then Start).</p>
<img width="196" height="240" alt="stop and start iis server after php" src="https://github.com/user-attachments/assets/bb766b93-d468-4a22-be70-ef7b854b9750" /><br><br>

<h3>Step 7: Install and Configure osTicket.</h3><br>

<p>A. In “osTicket-Installation-Files” folder, unzip “osTicket-v1.15.8.zip” and copy "upload" to into “C:\inetpub\wwwroot” and rename "upload" to "osTicket".</p>
<img width="305" height="122" alt="Screenshot from 2026-12-22 18-45-15" src="https://github.com/user-attachments/assets/25f66af2-f762-45ba-a290-72a62a50f01b" /><br><br>

<p>B. Reload IIS server (click Stop then Start).</p>

<p>C. Within IIS, Navigate to sites-> Default-> osTicket and on far right click “Browse *:80”.</p>
<img width="912" height="344" alt="clock browse 80" src="https://github.com/user-attachments/assets/cb50bcac-cd96-4404-875e-7159b94d5154" /><br><br>

<p>- You will reach osTicket Installer and see some extensions are not enabled.</p>
<img width="820" height="739" alt="some extensions not enabled" src="https://github.com/user-attachments/assets/ca8ec902-95d5-4d16-b493-f8442572b59c" /><br><br>

<p>D. To enable extensions, go to IIS, sites -> Default -> osTicket -> PHP Manager -> Enable or disable an extension and enable php_imap.dll, php_intl.dll, and php_opcache.dll.</p>
<img width="908" height="694" alt="php extensions iis" src="https://github.com/user-attachments/assets/1b569cf0-9ef0-4e42-92e2-1058e4906e57" /><br><br>

<p>- Refresh osTicket in browser and you will see the extensions are now added.</p>
<img width="746" height="728" alt="extensions enabled" src="https://github.com/user-attachments/assets/26510293-02d3-4ad9-bf57-dbdacd8ff147" /><br><br>

<p>E. Rename: ost-sampleconfig.php to ost-config.php from C:\inetpub\wwwroot\osTicket\include\ost-sampleconfig.php
</p>
<img width="207" height="58" alt="ost config" src="https://github.com/user-attachments/assets/52f3d4de-abd1-4b5c-b1e1-3125ee391099" /><br><br>

<p>F. Assign Permissions, right click ost-config.php-> Properties-> Security -> Advanced -> Disable Inheritance -> "Remove all inherited permissions from this object".</p><br>

<p>G. Click Add (Add permissions) then click select a principal and type Everyone in bottom box (FOR LAB PURPOSES ONLY). Toggle full permissions and apply settings.</p>
<img width="489" height="287" alt="permission to all " src="https://github.com/user-attachments/assets/8055215b-bbfd-4e87-8bb4-fe86e15591e8" /><br><br>

<h3>Step 8: Continue setting up osTicket in Browser.</h3>

<p>A. Create Credentials for osTicket(I used fake email for lab purposes) for System Settings and Admin User.</p>
<img width="828" height="630" alt="setup OSTicket creds" src="https://github.com/user-attachments/assets/44fce6f9-0f03-4474-a733-bb38980adb36" /><br><br>

<p>B. Install "HeidiSQL" in “osTicket-Installation-Files” folder.</p>
<img width="706" height="507" alt="install heidi " src="https://github.com/user-attachments/assets/63427c95-7817-40b0-8a42-e3e40a60a18c" /><br><br>

<p>C. Launch HeidiSQL and create new database with same user and password credentials as when we created MySQL server in beginning. Click open.</p>

<p>D. Click Unnamed top right -> Create new -> Database and name it "osTicket".</p>
<img width="885" height="266" alt="create database heidi" src="https://github.com/user-attachments/assets/5e23d5b4-2023-4dff-9a16-8e12254eb10b" /><br><br>

<p>E. Go back to osTicket in browser and put "osTicket" into MySQL Databse field and the username and password you just created when creating database.</p>

<p>F. CLick Install Now. Now we have finished Installing and Configuring for osTicket and this concludes the lab.</p>

<br />

