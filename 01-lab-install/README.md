<h1 align="center">Section 1: Active Directory Labs</h1>

<h1 align="center">Lab 01: Creating an Active Directory Virtual Machine</h1>

<h2>📌 Lab Overview</h2>

<p>
This lab focuses on establishing the foundations of an Active Directory environment using Oracle VM VirtualBox and Windows Server 2022. It covers creating and configuring a Windows Server virtual machine, installing Active Directory Domain Services (AD DS) and promoting the server to a Domain Controller.
</p>

<h2>🎯 Lab Objectives</h2>

<ul>
  <li>Create and configure a Windows Server 2022 virtual machine.</li>
  <li>Install Windows Server 2022 using an ISO image.</li>
  <li>Configure server hardware and initial settings.</li>
  <li>Install the Active Directory Domain Services role.</li>
  <li>Promote the server to a Domain Controller.</li>
  <li>Create a new Active Directory forest and domain.</li>
</ul>

<hr>

<h2>💻 Task 1: Downloading the Required Software</h2>

<p>
First, I downloaded and installed <strong>Oracle VM VirtualBox</strong> to provide the virtualisation environment required to run the Windows Server virtual machine.
</p>

<p>
I also downloaded the following operating system ISO images for use throughout the Active Directory lab environment:
</p>

<ul>
  <li>Windows Server 2022</li>
  <li>Windows 11</li>
</ul>

<hr>

<h2>🖥️ Task 2: Creating the Windows Server 2022 Virtual Machine</h2>

<p>
Opened Oracle VM VirtualBox and selected <code>New</code> to create a virtual machine. I named the virtual machine <code>Windows Server 2022</code> and selected the appropriate operating system type and version.
</p>

<p>
Before starting the virtual machine, I configured the following hardware resources:
</p>

<ul>
  <li><strong>Processors:</strong> 2 CPUs</li>
  <li><strong>Base Memory:</strong> 8192 MB (8 GB)</li>
</ul>

<p align="center">
  <img src="images/01-VM-settings.png" width="800" alt="Windows Server virtual machine hardware settings in VirtualBox">
</p>

<p>
After starting the virtual machine, I encountered a message indicating that no bootable medium was available.
</p>

<p>
To resolve this, I navigated to <code>Devices → Optical Drives</code> and mounted the Windows Server 2022 ISO image. The virtual machine was then able to boot from the installation media.
</p>

<p align="center">
  <img src="images/02-VM-start.png" width="800" alt="Windows Server virtual machine starting in VirtualBox">
</p>

<p>
During installation, I selected <code>Windows Server 2022 Standard Evaluation (Desktop Experience)</code> to install the graphical user interface (GUI) version of Windows Server.
</p>

<p align="center">
  <img src="images/03-windows-desktop.png" width="800" alt="Windows Server 2022 installation edition selection">
</p>

<p>
I proceeded through the installation wizard and configured the Administrator password once installation was complete.
</p>

<p align="center">   <img src="images/04-install.png" width="800" alt="Windows Server 2022 installation process"> </p>

<p> Windows Server 2022 was successfully installed and ready for further configuration. </p>

<p align="center">   <img src="images/05-server.png" width="800" alt="Windows Server 2022 desktop after installation"> </p>

<hr>

<h2>🛠️ Task 3: Installing Active Directory Domain Services</h2>

<p>
Before installing Active Directory, I renamed the server to <code>Sco-DC-01</code> to identify its role within the domain environment.
</p>

<p>
I opened Server Manager and navigated to <code>Manage → Add Roles and Features</code> to begin installing the required server role.
</p>

<p>
Within the Server Roles section, I selected <strong>Active Directory Domain Services (AD DS)</strong>, accepted the required additional features and proceeded with the installation.
</p>

<p align="center">
  <img src="images/06-install-ad.png" width="800" alt="Installing the Active Directory Domain Services server role">
</p>

<hr>

<h2>🌐 Task 4: Promoting the Server to a Domain Controller</h2>

<p>
Once the AD DS role had been installed, I selected the notification flag in Server Manager and chose <code>Promote this server to a domain controller</code>.
</p>

<p>
I selected <code>Add a new forest</code> and configured the following root domain:
</p>

<p>
<code>AD-DSLab.com</code>
</p>

<p>
I then configured the required Domain Controller settings, including the Directory Services Restore Mode (DSRM) password, before reviewing and completing the installation wizard.
</p>

<p>
The server automatically restarted to apply the Active Directory configuration.
</p>

<p>
After restarting, I signed in using the domain Administrator account and verified that the new Active Directory domain had been successfully created.
</p>

<p align="center">
  <img src="images/07-domain.png" width="800" alt="Successfully configured Active Directory domain">
</p>

<hr>

<h2>📚 Skills Demonstrated</h2>

<ul>
  <li>Virtualisation and virtual machine deployment using Oracle VM VirtualBox.</li>
  <li>Windows Server 2022 installation and initial configuration.</li>
  <li>Virtual machine hardware and resource allocation.</li>
  <li>Windows Server hostname configuration.</li>
  <li>Active Directory Domain Services (AD DS) installation.</li>
  <li>Domain Controller promotion and configuration.</li>
  <li>Active Directory forest and domain creation.</li>
  <li>Windows Server administration using Server Manager.</li>
</ul>
