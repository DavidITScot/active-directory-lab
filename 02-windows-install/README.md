<h1>Lab 02: Installing Windows 11 Pro</h1>

<h2>📋 Lab Overview</h2>

This lab focuses on installing and configuring a Windows 11 Pro virtual machine using Oracle VM VirtualBox. Using the Windows 11 ISO downloaded in the previous lab, I will create a client machine that will later be connected to the Active Directory domain environment.

<h2>🎯 Lab Objectives</h2>
<ul>
<li>Create a Windows 11 virtual machine using Oracle VM VirtualBox.</li>

<li>Mount the Windows 11 ISO image and begin installation.</li>

<li>Install and configure Windows 11 Pro.</li>

<li>Prepare a Windows client machine for Active Directory integration.</li>
</ul>

<h2>⚙️ Task 1: Creating a Windows 11 Virtual Machine</h2>

Using the Windows 11 ISO downloaded in the previous lab, I opened Oracle VM VirtualBox and selected <code>New</code> to create a virtual machine.

I named the virtual machine <code>Windows 11 Lab</code> and proceeded with the configuration. Once created, I started the virtual machine and mounted the Windows 11 ISO file when prompted.

<h2>💻 Task 2: Installing Windows 11 Pro</h2>

After booting from the ISO, I followed the Windows installation prompts until reaching the operating system edition selection screen.

I selected <code>Windows 11 Pro</code>, as this edition supports joining an Active Directory domain, which will be required for connecting the client machine to the domain controller later.

I then continued with the Windows installation process.

<p align="center">
  <img src="images/1-2-installing-windows.png" width="500" alt="Windows 11 installation in progress">
</p>

<h2>👤 Task 3: Configuring the Windows User Account</h2>

Once Windows 11 Pro had finished installing, I completed the initial Windows setup process.

When prompted to create a local user account, I used the username <code>User1</code> and proceeded through the remaining configuration steps.

After completing the setup, Windows 11 successfully loaded to the desktop, confirming that the client virtual machine was ready for further configuration.

<p align="center">
  <img src="images/1-3-windows-working.png" width="500" alt="Windows 11 successfully installed">
</p>

<h2>🛠️ Skills Learnt</h2>
<ul>
<li>Creating and configuring Windows client virtual machines.</li>

<li>Installing Windows 11 Pro using an ISO image.</li>

<li>Configuring local Windows user accounts.</li>

<li>Understanding the requirements for Active Directory domain integration.</li>

<li>Preparing a Windows client environment for domain connectivity.</li>
</ul>
