<h1>Section 3: Additional IT Support Skills </h1>

<h1>Lab 13: Basic Powershell Fundamentals</h1>

<h2>Task 1: Checking Computer Name & System Informtiaion </h2>
Opened powershell 
entered <code>hostname</code> to get the hostname of the computer
enetered <code>systeminfo</code> to get information about the computer 
this is useful for to troubleshoot OS version and hardware information without going through several windows settings 
### pic 1 

<h2>Task 2: Checking Network Configuration & Connectivity</h2>
on powershell typed <code>ipconfig /all</code> to see additonal information to the network compared to <code>ipconfig</code>
can also <code>ping</code> to see if any replies will come back, if not, there isnt a connection 
in this case, ethernet 2 is down, as ive disconnected the internter thus no replies would be sent back 
fix: connect to the internet 
### pic 2

<h2>Task 3: View Running Processes</h2>
entering <code>Get-Process</code> will display all running windows processes on this computer
entering <code>Get-Process | Sort-Object CPU -Descending</code> will show processes using the most CPU usage (Used documentation to find this powershell command) 
this helps to see what processes are running high CPU usage 
### pic 3

<h2>Task 4: Checking Window Services</h2>
<code>Get-Service</code> shows all windows services on this device 
<code>Get-Service -Name ***</code> replacing the *** with a servce name i.e. spooler
this shows the service indivudally
used to look for a windows service quickly and independtly to see its status 

###pic 4

