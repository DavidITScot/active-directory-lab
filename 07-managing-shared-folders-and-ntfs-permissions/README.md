
<h1>Lab 7: Managing Shared Folders and NTFS Permissions</h1>
<code>Note: Follow comapnies shared folder/premission policies/documentations, this is a demonstration purposes</code>

<h2>Task 1: Creating the Departmenatal Folder</h2>
On the Windows Server 2022 VM
I went to File Explorer 
went to the <code>Local Disk (C:)</code> and made a new file called <code>Company Data</code>
Made a new file inside <code>Company Data</code> called <code>Sales</code>
### pic 1

Task 2: Configuring Folder Sharing 
I went to propties on the <code>Sales</code> folder and went into the Sharing tab and then clicked <code>Advanced Sharing</code> 
I changed the share name to <code>Sales</code>
Next I went into the <code>Permissions</code> and removed everyone from the Group or user names section 
I clicked on <code>Add</code> and added the <code>Sales-Department</code> Group 
I gave them the read and change permissions
### Pic 2

Task 3: Configuring NTFS Permissions
I went to proiprtie on the sales folder and went to the secuirty tab 
added the sales department into the group 
I seleected the sales department on the permissions section and selected them Modify, Read & Execute, List folder content, Read and Write then applied these permissions
###pic 3

Task 4: Accessing the Shared Folder from Sales User
Logged into as Emma Wilson and opened file explorer
Found the file meaning Emma from sales can access the shared folder
### pic 4

Task 5: Testing Permissions
I put the address in the file explorer address <code>\\Sco-DC-01\Sales</code> and made a new document called <code>Sale-test</code>
Permission to create and modify has been confirmed 
## pic 5

Task 6: Verifying Unauthroised User Account
I logged into John Smith from IT and attemopted to access the file 
I was greeted with an error saying he doesnt have the permissions
### pic 6






