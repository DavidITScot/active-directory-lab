<h1>Lab 14: Windows Server Backup and Recovery</h1>

<code>Note: Follow backup and recovery policies for an organisation, this is a demonstration</code>
<h2>Task 1: </h2>
Go to file explorer on the Windows 11 VM and make a new folder called <code>ServerBackups</code> in the Local Disk (C:) 
open proprties -> sharing tab -> advanded proprirties
Make share name <code>ServerBackups</code>
select permissions and add/remove where necessaroy 
I couldn't add John, however upoun further examination, i seen the location was for the client machine and not the domian controller, i changed this and was able to add John
## pic1 

<h2>Task 2: Installing Windows Server Backup</h2>
On the Windows Server 2022 VM
Go to manage -> add roles and features
go throiugh list until at featreres and click <code>Windows Server Backup</code> and click install 
### pic 2

Task 3: Configuring a Backup
Find Windows Server Backup on the tool bar and clicked Local Backup 
clicked on the action bar to the right called <code>Backup Once</code>
Went custum options added the Sales folder from a previous lab to be backed up 
I selected <code>Remote shared folder</code> and put <code>\\Lab1\ServerBackups</code> as the path
used <code>hostname</code> to figure out the network location 
### pic 3
<h2>Task 4: Verify Backup</h2>
Went back onto the Windows 11 VM and checked the Local Disk 
seen that the ServerBackup folder contained a Windows Image Backup 
### pic 4
<h2>Task 5: </h2>
On the Server VM 
I went back to the server backup panel 
choose local backup, then Revcover from the action panel 
On the detals section I chose A backup stored in another location  -> Remote shared folder
put the network path <code>\\Lab1\ServerBackups</code>
choose time and date and then files and folder
navigated until i found the <code>Sales</code> folder and selected <code>Sales-test.txt</code>
Made a new folder called <code>RecoveredFiles</code> and selected that as the location 
### pic 5

<h2>Task 6: Verify Backup</h2>
went onto the <code>RecoveredFiles</code> folder and seen that the backup was successful and the txt file was backedup. 
### pic 6 
