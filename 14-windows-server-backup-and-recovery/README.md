<h1>Lab 14: Windows Server Backup and Recovery</h1>

<code>Note: Backup and recovery procedures should follow an organisation's policies. The configuration used in this lab is for demonstration purposes.</code>

<h2>Support Ticket</h2>

<h3>Subject</h3>
Configuring a backup and recovering business data.

<h3>Request Description</h3>
The IT department requires a backup of the company's Sales shared folder. Configure Windows Server Backup to store the backup on a separate machine and demonstrate that individual files can be recovered successfully.

<h2>Lab Overview</h2>

This lab involved installing Windows Server Backup, configuring a backup of the Sales shared folder and recovering a file to an alternative location.

<h2>Lab Objectives</h2>

<ul>
<li>Configure a shared folder to store backups.</li>
<li>Install Windows Server Backup.</li>
<li>Back up a shared folder to a remote location.</li>
<li>Recover an individual file from a backup.</li>
<li>Verify that the recovered file is accessible.</li>
</ul>

<h2>Task 1: Creating the Backup Destination</h2>

1. On the Windows 11 VM, I opened File Explorer and created a folder called <code>ServerBackups</code> on the C: drive.
2. Opened the folder properties, selected the Sharing tab and opened Advanced Sharing.
3. Enabled folder sharing and set the share name to <code>ServerBackups</code>.
4. Opened Permissions and configured the required access permissions.
5. Initially, I couldn't find John Smith when adding permissions. I realised the location was set to the client machine rather than the domain, so I changed it to <code>AD-DSLab.com</code> and was able to add him.

<p align="center">
<img src="images/14-1-john.png" width="800" alt="John Smith added to folder permissions">
</p>

<h2>Task 2: Installing Windows Server Backup</h2>

1. On the Windows Server 2022 VM, I opened Server Manager.
2. Selected Manage and then Add Roles and Features.
3. Continued through the wizard until I reached the Features section.
4. Selected <code>Windows Server Backup</code> and completed the installation.

<p align="center">
<img src="images/14-2-success.png" width="800" alt="Windows Server Backup successfully installed">
</p>

<h2>Task 3: Configuring a Backup</h2>

1. Opened Windows Server Backup from the Tools menu in Server Manager.
2. Selected Local Backup and clicked Backup Once from the Actions panel.
3. Selected Custom and added the Sales folder created in a previous lab.
4. Selected Remote shared folder as the backup destination.
5. Entered <code>\\Lab1\ServerBackups</code> as the network path. I used the <code>hostname</code> command on Windows 11 to identify the correct computer name.
6. Completed the wizard and started the backup.

<p align="center">
<img src="images/14-3-backup.png" width="800" alt="Configuring the Windows Server backup">
</p>

<h2>Task 4: Verifying the Backup</h2>

1. I returned to the Windows 11 VM and opened the <code>ServerBackups</code> folder on the C: drive.
2. Confirmed that a <code>WindowsImageBackup</code> folder had been created, indicating that the backup data was stored successfully.

<p align="center">
<img src="images/14-4-folder.png" width="800" alt="WindowsImageBackup folder on Windows 11">
</p>

<h2>Task 5: Recovering a File</h2>

1. On the Windows Server 2022 VM, I reopened Windows Server Backup and selected Recover from the Actions panel.
2. Selected a backup stored in another location and chose Remote shared folder.
3. Entered <code>\\Lab1\ServerBackups</code> to locate the backup.
4. Selected the appropriate backup date and time, followed by Files and folders.
5. Navigated to the Sales folder and selected <code>Sales-test.txt</code>.
6. Chose to recover the file to an alternate location and created a folder called <code>RecoveredFiles</code> on the Server VM.
7. Selected this folder as the recovery destination and completed the recovery.

<p align="center">
<img src="images/14-5-recovered.png" width="800" alt="Recovering Sales-test.txt from backup">
</p>

<h2>Task 6: Verifying File Recovery</h2>

1. Opened the <code>RecoveredFiles</code> folder on the Server VM.
2. Confirmed that <code>Sales-test.txt</code> was present, verifying that the file had been successfully recovered.

<p align="center">
<img src="images/14-6-success.png" width="800" alt="Successfully recovered Sales-test.txt">
</p>

<h2>Ticket Resolution</h2>

The Sales shared folder was successfully backed up to the Windows 11 VM using Windows Server Backup. I then recovered an individual text file to an alternative location and confirmed that it was accessible.

<h2>Skills Learnt</h2>

<ul>
<li>Installing and configuring Windows Server Backup.</li>
<li>Creating and managing shared folders.</li>
<li>Configuring share and folder permissions.</li>
<li>Using UNC paths to access network shares.</li>
<li>Backing up data to a remote shared folder.</li>
<li>Recovering individual files from backups.</li>
<li>Verifying backup and recovery operations.</li>
</ul>
