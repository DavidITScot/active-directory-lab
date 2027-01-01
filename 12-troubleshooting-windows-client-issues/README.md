<h1>Lab 12: Traoubleshooting Windows Client Issues</h1>

<h2>Task 1: Checking System Information</h2>
Log into the machine with the issues
right click the start menu and choose system 
this gives information about the components of the machine which could be useful for furuther troubleshooting
### pic 1

<h2>Task 2: Investinging Running Porcesses</h2>
click together <code>CTRL + ALT + DEL</code> and select task manager
checked the running procvesses, escpecially CPU, Memory, Disk to see if anything is over threshold that could slow the comoputer down 
if app is not responing, this is where you can end the process 
<code>Note: DO NOT CLOSE WINDOWS PROGRAMS UNFAMILAIR - THIS CAN EFFECT THE COMPUTER</code>
no issues were found
### pic 2

<h2>Task 3: Check Network Connectivty </h2>
go to command prompt and enter <code>ipconfig</code> to get the network configurtaion 
ping the domain controller to see if connectivty is valid
the ping came back 4 replies
<code>nslookup AD-DSLab.com</code> to see if the name resolves correctly, it does

<h2>Task 4: Checking Windows Services</h2>
on windows search bar, search services
review all the services to make sure they are running and not stopped
for printer issues, look for print spooler, make sure its running 
### pic 3

Task 5: Reviewing Windows Event Viewer
right click the start menu and select event viewer
to see windows system logs
expland the windows logs and click system 
double click a log to get more information 
### pic 4
<h2>Task 6: Verify</h2>
This computer has no issues
this lab was to look at different applications that can be used to troubleshoot windows client issues 





