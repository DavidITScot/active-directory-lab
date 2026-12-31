<h1>Lab 07: Managing Shared Folders and NTFS Permissions</h1>

<code>Note: Always follow company policies and documentation when configuring shared folders and permissions. This lab is for demonstration purposes.</code>

<h2>Support Ticket</h2>

<h3>Subject</h3>

Creating a shared folder for the Sales department.

<h3>Request Description</h3>

Banana Ltd wants to provide its Sales department with a shared network folder where employees can store and access departmental documents.

The IT Manager has requested that access is restricted to Sales employees, preventing staff from other departments from accessing the folder.

I have been asked to create the shared folder, configure the necessary permissions and test access using different employee accounts.

<h2>Lab Overview</h2>

In this lab, I will create a shared folder for the Sales department and configure permissions to control who can access it. I will use an existing Active Directory security group and test access using different domain accounts.

<h2>Lab Objectives</h2>

- Create a departmental shared folder.
- Configure Share and NTFS permissions.
- Assign access through Active Directory security groups.
- Test access using different domain accounts.

<h2>Task 1: Creating the Departmental Folder</h2>

1. On the Windows Server 2022 VM, I opened File Explorer and navigated to the <code>Local Disk (C:)</code>.
2. I created a new folder called <code>CompanyData</code>.
3. Inside CompanyData, I created another folder called <code>Sales</code>.

<p align="center">
<img src="images/7-1-company.png" width="800" alt="Company Data Folder">
</p>

<h2>Task 2: Configuring Folder Sharing</h2>

1. I right-clicked the <code>Sales</code> folder and opened Properties.
2. Under the Sharing tab, I selected <code>Advanced Sharing</code> and enabled folder sharing.
3. I set the share name to <code>Sales</code>.
4. Under Permissions, I removed the <code>Everyone</code> group and added the existing <code>Sales-Department</code> security group. <code>Note: Keep Administrators with full control in group - this was added later due to my mistake</code>
6. I granted the group <code>Read</code> and <code>Change</code> permissions and applied the changes.

<p align="center">
<img src="images/7-2-permissions.png" width="800" alt="Share Permissions">
</p>

<h2>Task 3: Configuring NTFS Permissions</h2>

1. Opened the Properties of the Sales folder and selected the <code>Security</code> tab.
2. Selected Edit and added the <code>Sales-Department</code> security group.
3. granted the group <code>Modify</code>, <code>Read & Execute</code>, <code>List Folder Contents</code>, <code>Read</code> and <code>Write</code> permissions.
4. Applied the changes to save the new permissions.

<p align="center">
<img src="images/7-3-ntfs.png" width="800" alt="NTFS Permissions">
</p>

<h2>Task 4: Accessing the Shared Folder</h2>

1. I switched to the Windows 11 VM and signed in using Emma Wilson's Sales account.
2. I opened File Explorer and entered <code>\\SCO-DC-01\Sales</code> into the address bar.
3. The shared folder opened successfully, confirming that Emma could access the Sales department's files.

<h2>Task 5: Testing Folder Permissions</h2>

1. While signed in as Emma, I opened the Sales shared folder.
2. I created a new text document called <code>Sales-Test</code>.
3. I opened the document, entered some text and saved it successfully.

This confirmed that Emma could create and modify files within the shared folder.

<p align="center">
<img src="images/7-5-verify.png" width="800" alt="Testing Folder Permissions">
</p>

<h2>Task 6: Testing Unauthorised Access</h2>

1. I signed out of Emma's account and logged in using John Smith's IT account.
2. I opened File Explorer and attempted to access <code>\\SCO-DC-01\Sales</code>.
3. Windows displayed an access denied message, confirming that John did not have permission to access the Sales shared folder.

<p align="center">
<img src="images/7-6-unauthorised.png" width="800" alt="Unauthorised Access Denied">
</p>

<h2>Ticket Resolution</h2>

The Sales shared folder was created successfully, with Share and NTFS permissions configured using the Sales-Department security group. I confirmed that Emma could access and create files, while John from IT was denied access.

<h2>Skills Learnt</h2>

- Creating and managing shared folders.
- Configuring Share and NTFS permissions.
- Managing folder access through security groups.
- Testing authorised and unauthorised access.
- Troubleshooting network share permissions.
