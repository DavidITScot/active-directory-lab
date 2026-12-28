<h1>Lab 3: Setting up a DNS server & Joining Client to Domain </h1>
<h2>Lab Overview</h2>
<h2>Lab Objectvies</h2>

<h2>Task 1: Set server to have static IP</h2>
On the Windows Server, I changed the VM network settings to host-only Adapter. I went to control panel, view network status and tasks, change adapter settings and went onto the Ethernet then proptoies and then Internet Protocol Version 4 (TCP/IPv4). Next I went to use the following IP address and filled a static IP address

<h2>Task 2: Setting static IP address to client machine</h2>
I repeted the same process for the client machine 
To verify, I pinged on the client machine using <code>ping AD-DSLab.comn</code> and reviced 4 packets.
### Pic 1

<h2>Joining client computer to domain</h2>
To join client to the domain, I went onto the client's VM and went to propties on this PC, clicked on Domain or Workgroup, clicked change and put the name of <code>AD-DSLab.com</code> into the bar.
##pic 2
I put in the user name and password and succesfully joined client to the domain
###pic 3
to verify i went to the server to see if the computer has joined and it has 
###pic 4
