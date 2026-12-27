<h1>Lab 1: Creating the Active Directory Virtual Machine</h1>
<h2>Lab Overview</h2>
<h2>Lab Objectives</h2>

<h2>Task 1: Downloading the programs</h2>
Firstly, I downloaded Oracle Virtual Machine and then downloaded the Windows Server 2022 ISO and also the Windows 11 ISO 

<h2>Task 2: Creating the Windows Server 2022 VM</h2>
I clicked on Oracle Virtual Machine and click new, I name the server <code>Windows Server 2022</code> and change the <code>OS Version</code> to Windows 2022
I went onto settings before starting up and changed the processor to the VM to have 2 CPUs and changed the motherboard to have a <code>Base Memory</code> of <code>8192 MB</code>.
###Pic 1
I started up the VM and no boot drive mounted was recieved. I went to <code>Devices</code> then <code>Optical Drives</code> and choose the Windows Server 2022 ISO and then refeshed the VM and got to the instillation screen and started to install it.
###Pic 2
I then choose the <code>Windows Server 2022 Evalulation (Desktop Ecperoance)</code>
###pic 3
then I let it install
###pic 4
Once complete, add an appropriate password and the server has been downloaded.
### pic 5

<h2>Task 3: Installing Active Directory Domain Service & changing Domain Controller</h2>
Firstly, i changed the name of the Server to <code>Sco-DC-01</code>
Too add AD, I went to <code>Manage</code> then <code>Add Roles and Features</code>. I went through the process until I was at <code>Server Roles</code>, I clicked <code>Active Directory Domain Services</code>. I then installed.
### pic 6
Once complete I promoted the server to be a domain and added a new forest Acalled <code>AD-DSLab.com</code>, I picked the appropriate oiptions and then installed it and then did a reset.
I checked if it was siccessful and it was
###pic 7
