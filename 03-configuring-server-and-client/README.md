<h1>Lab 03: Configuring Network Connectivity and Joining a Client to the Domain</h1>

<h2>📋 Lab Overview</h2>

This lab focuses on configuring network settings and establishing connectivity between the Windows Server and Windows 11 client machines. I will configure static IP addresses, verify DNS connectivity and join the client machine to the Active Directory domain.

<h2>🎯 Lab Objectives</h2>
<ul>
<li>Configure the Windows Server with a static IP address.</li>

<li>Configure the Windows client with a static IP address.</li>

<li>Establish network connectivity between the server and client.</li>

<li>Verify DNS name resolution.</li>

<li>Join the Windows 11 client machine to the Active Directory domain.</li>

<li>Verify that the client has successfully joined the domain.</li>
</ul>

<h2>⚙️ Task 1: Configuring a Static IP Address on the Server</h2>

On the Windows Server virtual machine, I first changed the network adapter settings in Oracle VM VirtualBox to <code>Host-Only Adapter</code> to allow communication between the server and client machines.

I then navigated to Control Panel, selected <code>Network and Sharing Center</code>, followed by <code>Change adapter settings</code>.

I opened the Ethernet adapter properties, selected <code>Internet Protocol Version 4 (TCP/IPv4)</code> and configured the server to use a static IP address rather than obtaining one automatically.

<h2>🌐 Task 2: Configuring a Static IP Address on the Client</h2>

I repeated the same process on the Windows 11 client machine, configuring its Ethernet adapter with a static IP address within the same network as the server.

Once both machines had been configured, I tested network connectivity and DNS resolution from the client using the following command:

<code>ping AD-DSLab.com</code>

The command successfully returned four packets, confirming that the client could resolve the domain name and communicate with the server.

<p align="center">
  <img src="images/3-1-packets.png" width="500" alt="Successful ping test showing received packets">
</p>

<h2>💻 Task 3: Joining the Client Machine to the Domain</h2>

With network connectivity established, I proceeded to join the Windows 11 client machine to the Active Directory domain.

On the client machine, I opened <code>This PC</code> properties, navigated to <code>Domain or Workgroup</code> and selected <code>Change</code>.

I entered the domain name <code>AD-DSLab.com</code> and confirmed the changes.

<p align="center">
  <img src="images/3-2-domain.png" width="500" alt="Entering the Active Directory domain name">
</p>

When prompted, I entered the domain administrator credentials to authorise the client machine to join the domain.

Windows confirmed that the computer had successfully joined the domain. I then restarted the client machine to apply the changes.

<p align="center">   <img src="images/3-3-in-domain.png" width="500" alt="Windows client successfully joined to the domain"> </p>

<h2>🔍 Task 4: Verifying Domain Membership</h2>

To verify that the client machine had successfully joined the domain, I returned to the Windows Server and opened <code>Active Directory Users and Computers</code>.

I navigated to the domain and checked the Computers container, where I confirmed that the Windows 11 client machine was listed.

This verified that the client computer had successfully joined the Active Directory domain.

<p align="center">
  <img src="images/3-4-verify.png" width="500" alt="Verifying the client computer in Active Directory Users and Computers">
</p>

<h2>🛠️ Skills Learnt</h2>
<ul>
<li>Configuring static IPv4 addresses on Windows Server and Windows client machines.</li>

<li>Configuring Host-Only networking in Oracle VM VirtualBox.</li>

<li>Understanding DNS name resolution and network connectivity.</li>

<li>Using the <code>ping</code> command to troubleshoot and verify connectivity.</li>

<li>Joining Windows client machines to an Active Directory domain.</li>

<li>Verifying domain membership through Active Directory Users and Computers.</li>
</ul>
