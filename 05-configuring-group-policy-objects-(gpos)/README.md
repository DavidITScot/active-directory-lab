<h1>Lab 05: Configuring Group Policy Objects (GPO)</h1>

<h2>Support Ticket</h2>

<h3>Subject</h3>

Apply access restrictions to the Sales department using Group Policy.

<h3>Request Description</h3>

The IT Manager at Banana Ltd has requested that access to the Control Panel and Windows Settings be restricted for employees within the Sales department.

The restriction should be applied centrally through Group Policy Management to ensure that all users within the department are subject to the same settings.

<h3>Requirements</h3>

- Create a Group Policy Object for the Sales department.
- Configure restrictions to prevent access to the Control Panel and Windows Settings.
- Apply the policy to the Sales Organisational Unit (OU).
- Test the policy using a Sales department user account.
- Verify that the policy has been applied successfully.

<h2>Lab Overview</h2>

In this lab, I will create and configure a Group Policy Object (GPO) to apply restrictions to the Sales department. I will configure a policy to prevent users from accessing the Control Panel and Windows Settings, then test the policy on a Windows 11 client to confirm that it has been applied successfully.

<h2>Lab Objectives</h2>

- Create and link a Group Policy Object to an Organisational Unit (OU).
- Configure administrative template settings within Group Policy.
- Apply restrictions to users within the Sales department.
- Update Group Policy on a Windows 11 client.
- Test and verify that the configured policy is working.

<h2>Task 1: Opening Group Policy Management</h2>

1. Logged into the Windows Server and opened <code>Server Manager</code>.
2. Selected <code>Tools</code> and opened <code>Group Policy Management</code>.
3. Expanded the forest and navigated to the Sales Organisational Unit (OU).

<p align="center">
&#x20; <img src="images/5-1-gpo-location.png" width="800" alt="GPO location">
</p>

<h2>Task 2: Creating a Group Policy Object</h2>

1. Right-clicked the Sales OU.
2. Selected <code>Create a GPO in this domain, and Link it here</code>.
3. Named the new policy <code>Sales-Department-Restrictions</code>.
4. Created the GPO and linked it directly to the Sales OU.

<p align="center">
<img src="images/5-2-sales-rest.png" width="800" alt="Sales restrictions">
</p>

<h2>Task 3: Configuring Group Policy Settings</h2>

1. Right-clicked the newly created <code>Sales-Department-Restrictions</code> GPO.
2. Selected <code>Edit</code> to open the Group Policy Management Editor.
3. Navigated to <code>User Configuration → Policies → Administrative Templates → Control Panel</code>.
4. Located the setting <code>Prohibit access to Control Panel and PC settings</code>.
5. Opened the setting, selected <code>Enabled</code> and applied the changes.

This configuration prevents users within the Sales OU from accessing the Control Panel and Windows Settings.

<p align="center">   
  <img src="images/5-3-enabled.png" width="800" alt="GPO enabled"> 
</p>

<h2>Task 4: Applying Group Policy to the Windows 11 Client\</h2>

1. Logged into the Windows 11 client using the Sales department account \<code>Emma Willson\</code>.
2. Opened Command Prompt.
3. Entered the following command to force a Group Policy update:

<code>gpupdate /force</code>


<p align="center">   
  <img src="images/5-4-update.png" width="800" alt="Updating via command line"> 
</p>

<h2>Task 5: Testing the Group Policy</h2>

1. While logged in as <code>Emma Willson</code>, attempted to open the Control Panel.
2. Windows displayed a restriction message, preventing access.
3. Confirmed that the Group Policy restriction was working as expected.

<p align="center">
<img src="images/5-5-restricted.png" width="800" alt="Restriction working">
</p>

<h2>Task 6: Verifying Applied Group Policies</h2>

1. Opened Command Prompt while logged in as <code>Emma Willson</code>.
2. Entered the following command to check which Group Policies had been applied:

<code>gpresult /r</code>

3. Reviewed the results and confirmed that <code>Sales-Department-Restrictions</code> appeared in the applied Group Policy list.

<p align="center">
 <img src="images/5-6-applied.png" width="5800" alt="Command line showing applied GPO">
</p>

<h2>Lab Outcome</h2>

Successfully created and configured a Group Policy Object for the Sales department. The policy was linked to the Sales OU and tested on a Windows 11 client. The Control Panel restriction worked as expected, and the <code>gpresult /r</code> command confirmed that the policy had been applied.



