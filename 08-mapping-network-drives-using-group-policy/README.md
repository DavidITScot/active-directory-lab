<h1>Lab 08: Mapping Network Drives Using Group Policy</h1>

<code>Note: Always follow company policies and documentation when configuring network drives and Group Policy. This lab is for demonstration purposes.</code>

<h2>Support Ticket</h2>

<h3>Subject</h3>

Automatically mapping departmental network drives.

<h3>Request Description</h3>

Banana Ltd wants to make it easier for employees to access departmental shared folders without having to enter the network path manually.

The IT Manager has requested that the Sales shared folder is automatically mapped as a network drive whenever a Sales employee signs in.

I have been asked to configure a Group Policy Object (GPO) to map the shared folder and test that it only applies to the Sales department.

<h2>Lab Overview</h2>

In this lab, I will use Group Policy Preferences to automatically map the Sales shared folder as a network drive. I will apply the policy to the Sales OU and test it using different domain accounts.

<h2>Lab Objectives</h2>

- Create and configure a Group Policy Object.
- Configure automatic network drive mapping.
- Apply Group Policy to a departmental OU.
- Test the mapped drive using different domain accounts.

<h2>Task 1: Opening Group Policy Management</h2>

1. On Windows Server 2022, I opened Server Manager and selected <code>Tools</code>.
2. I opened <code>Group Policy Management</code>.
3. I expanded the forest and domain until I reached the <code>Sales</code> organisational unit under <code>UK</code>.

<h2>Task 2: Creating the Group Policy Object</h2>

1. Right-clicked the <code>Sales</code> OU and selected <code>Create a GPO in this domain, and Link it here</code>.
2. Named the new GPO <code>Sales-Network-Drive</code>.
3. Selected OK to create the policy.

<p align="center">
<img src="images/8-1-gpo.png" width="800" alt="Creating Sales Network Drive GPO">
</p>

<h2>Task 3: Configuring the Network Drive</h2>

1. Right-clicked the new GPO and selected <code>Edit</code>.
2. Navigated to <code>User Configuration</code> > <code>Preferences</code> > <code>Windows Settings</code> > <code>Drive Maps</code>.
3. Right-clicked Drive Maps and selected <code>New</code> > <code>Mapped Drive</code>.
4. Changed the Action to <code>Update</code> and entered the shared folder path <code>\\SCO-DC-01\Sales</code> under Location.
5. Changed the drive letter to <code>S:</code> and set the label to <code>Sales Shared Folder</code>.
6. Ticked <code>Reconnect</code> so the drive would remain mapped when the user signed in again.
7. Selected Apply followed by OK to save the changes.

<p align="center">
<img src="images/8-2-map.png" width="800" alt="Configuring Network Drive Mapping">
</p>

<h2>Task 4: Applying Group Policy</h2>

1. I switched to the Windows 11 VM and signed in using Emma Wilson's Sales account.
2. I opened Command Prompt and ran <code>gpupdate /force</code> to refresh the Group Policy settings.
3. Once the update completed, I signed out of Emma's account.

<p align="center">
<img src="images/8-3-update.png" width="800" alt="Updating Group Policy">
</p>

<h2>Task 5: Verifying the Mapped Network Drive</h2>

1. Signed back into Windows 11 using Emma's account.
2. Opened File Explorer and selected <code>This PC</code>.
3. The <code>S:</code> drive appeared under Network Locations with the label Sales Shared Folder.
4. Opened the drive and confirmed that it displayed the contents of the Sales shared folder.

<p align="center">
<img src="images/8-4-success.png" width="800" alt="Successfully Mapped Sales Network Drive">
</p>

<h2>Task 6: Testing an Unauthorised Account</h2>

1. I signed out of Emma's account and logged in using John Smith's IT account.
2. I opened File Explorer and selected <code>This PC</code>.
3. I checked whether the Sales network drive had been mapped.
4. The S: drive was not displayed because the GPO was linked to the Sales OU rather than the IT OU.

<p align="center">
<img src="images/8-5-no-drive.png" width="800" alt="IT User Without Sales Network Drive">
</p>

<h2>Ticket Resolution</h2>

The Sales shared folder was successfully mapped as the S: network drive using Group Policy Preferences.

Emma received the mapped drive automatically when signing in, while John from IT did not receive the mapping. This confirmed that the policy was applying to the intended department.

<h2>Skills Learnt</h2>

- Creating and managing Group Policy Objects.
- Configuring Group Policy Preferences.
- Mapping network drives automatically.
- Applying policies to departmental OUs.
- Testing Group Policy using different domain accounts.




