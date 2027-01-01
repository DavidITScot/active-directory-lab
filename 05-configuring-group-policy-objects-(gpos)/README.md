<h1>Lab 05: Configuring Group Policy Objects (GPO)</h1>

<h2>Support Ticket</h2>

<h3>Subject</h3>

Applying access restrictions to the Sales department using Group Policy.

<h3>Request Description</h3>

Banana Ltd has requested that access to the Control Panel and Windows Settings be restricted for employees in the Sales department.

IT has been asked to configure the restriction centrally using Group Policy and test it on a Windows 11 client.

<h2>Lab Overview</h2>

In this lab, I created a Group Policy Object (GPO) for the Sales department to prevent users from accessing the Control Panel and Windows Settings. I then tested the policy using a Sales domain account to confirm that the restriction worked.

<h2>Lab Objectives</h2>

<ul>
<li>Create and link a Group Policy Object to an OU.</li>
<li>Configure user restrictions through Group Policy.</li>
<li>Apply the policy to the Sales department.</li>
<li>Test the policy on a Windows 11 client.</li>
<li>Verify that the policy has been applied successfully.</li>
</ul>

<h2>Task 1: Opening Group Policy Management</h2>

1. Logged into Windows Server 2022 using the administrator account.
2. Opened Server Manager and selected Tools.
3. Opened Group Policy Management.
4. Expanded the domain and navigated to the Sales OU.

<p align="center">
<img src="images/5-1-gpo-location.png" width="800" alt="Sales OU in Group Policy Management">
</p>

<h2>Task 2: Creating a Group Policy Object</h2>

1. Right-clicked the Sales OU.
2. Selected <code>Create a GPO in this domain, and Link it here</code>.
3. Named the policy <code>Sales-Department-Restrictions</code>.
4. Created the GPO and linked it to the Sales OU.

<p align="center">
<img src="images/5-2-sales-rest.png" width="800" alt="Sales Department Restrictions GPO">
</p>

<h2>Task 3: Configuring Group Policy Settings</h2>

1. Right-clicked the new GPO and selected Edit.
2. Navigated to <code>User Configuration → Policies → Administrative Templates → Control Panel</code>.
3. Opened <code>Prohibit access to Control Panel and PC settings</code>.
4. Set the policy to Enabled and applied the changes.

This prevents users affected by the policy from accessing the Control Panel and Windows Settings.

<p align="center">
<img src="images/5-3-enabled.png" width="800" alt="Enabled Control Panel restriction">
</p>

<h2>Task 4: Applying Group Policy to the Windows 11 Client</h2>

1. Logged into the Windows 11 client.
2. Opened Command Prompt.
3. Entered <code>gpupdate /force</code> to force a Group Policy update.
4. Waited for the update to complete.

<p align="center">
<img src="images/5-4-update.png" width="800" alt="Forcing a Group Policy update">
</p>

<h2>Task 5: Testing the Group Policy</h2>

1. Logged into Windows 11 using Emma Wilson's Sales domain account.
2. Attempted to open the Control Panel.
3. Windows displayed a restriction message and prevented access.
4. Confirmed that the policy was working as expected.

<p align="center">
<img src="images/5-5-restricted.png" width="800" alt="Control Panel access restriction">
</p>

<h2>Task 6: Verifying Applied Group Policies</h2>

1. Opened Command Prompt while logged in as Emma Wilson.
2. Entered <code>gpresult /r</code> to view the applied Group Policies.
3. Reviewed the results and confirmed that <code>Sales-Department-Restrictions</code> appeared in the applied policy list.

<p align="center">
<img src="images/5-6-applied.png" width="800" alt="Verifying the applied Group Policy">
</p>

<h2>Ticket Resolution</h2>

The Group Policy Object was successfully created and linked to the Sales OU. The Control Panel and Windows Settings restriction was tested using Emma Wilson's account and worked as expected. The <code>gpresult /r</code> command also confirmed that the policy had been applied.

<h2>Skills Learnt</h2>

<ul>
<li>Managing Group Policy Objects.</li>
<li>Linking GPOs to Organisational Units.</li>
<li>Configuring user restrictions.</li>
<li>Applying Group Policy updates.</li>
<li>Testing policies using domain accounts.</li>
<li>Verifying applied policies using command-line tools.</li>
</ul>


