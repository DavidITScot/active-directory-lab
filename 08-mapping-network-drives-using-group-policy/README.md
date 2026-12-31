<h1>Lab 8: Mapping Network Drives Using Group Policy</h1>

<h2>Task 1: Opening Group Policy Management</h2>
On the server I opened group policy management from the tools section 
expanded the forest until i reached the sales OU

<h2>Task 2: Creating the Group Policy Object</h2>
I edited the Sales OU and created a new GPO called <code>Sales-Network-Drive</code>
###pic 1 

<h2>Task 3: Configuring the Network Drive</h2>
I edited the new GPO and went down User Configuration -> Prefrences -> Window Settings -> Drive Maps
when on this section i edited the drive maps and selcted <code>create new map drive</code>
I made the action section to update and for the location, put the location of the folders path 
named the label <code>Sales Shared Folder</code> and changed tje drive letter to S
Also checked the reconnect section so the map would remain mapped for the user
Applied then Ok 
### pic 2 

Task 4: Applying Group Policy
Signed in as Emma and updated the policy using <code>gpupdate /force 
### pic 3

Task 5: Verifying the Mapped Network Drive 
I signed out of the account and logged back in 
opened file explorer and went onto This PC and the shared folder appeared
### pic 4

Task 6: Testing an Unauthrosied Account 
Singed in as John from It and attempted to see if the map drive was there was IT
It did not appear thus the group polivy has worked 
### pic 5




