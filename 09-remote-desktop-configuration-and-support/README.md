<h1>Lab 9: Remote Desktop Configuration and Support</h1>
<code>Note: follow companies polocies for RDP, this will be a windows 11 VM RDP to the Windows 2022 server as I dont have the memory space for another VM, this is for demonstartion only</code>

<h2>Task 1: Enabling Remote Desktop</h2>
On the server I went to local server and on <code>Sco-DC-01</code> I located <code>Remote Desktop</code> and selected <code>Allow remote connections to this computer</code> and applied it 
### pic 1 

Task 2: Configuring Remote Desktop Permissions
I went back into the settings and clicked <code>Select Users</code>
clicked <code>Add</code> and added John Smith from IT to the list 
### pic 2

Task 3: Checking Windows Firewall 
I went to the start menu and looked for <code> Windows Defender Firewall with Advanced Securtiy</code>
checked that the RDP rules were enabled 
### pic 3

Task 4: Finding the Server Hostname and IP Address
I went onto command prompt and put <code>hostname</code> and <code>ipconfig</code> to get the host name and IP configuration 

Task 5: 
Attmepted RDP as john however couldnt access it 
John was added as user to use RDP 
went into server and searched for <code>secpol.msc</code> look for polcies -> user rights assigments and found <code>Allow log on through Remote Desktop Services</code> only administrators was presnet to added Remote Desktop Users 
Attemptee again and was able to get in 

task 6: Verify 
Interacted as John on the server to verify it was working 
I disconnected from the RDP and disbaled RDP on server 
###pci 4



