<h1>Lab 04: Managing Active Directory Users and Groups</h1>

<h2>Support Ticket</h2>

<h3>Subject</h3>

Onboarding new employees and setting up departmental access.

<h3>Request Description</h3>

Banana Ltd is expanding its operations into the United Kingdom and needs new employees added to its Active Directory environment.

IT has been asked to create employee accounts, organise them into the correct departmental Organisational Units (OUs) and assign them to their relevant security groups.

<h2>Lab Overview</h2>

In this lab, I created departmental OUs, set up employee accounts and assigned users to the appropriate security groups. I then used a Windows 11 client to test domain authentication and verify group membership.

<h2>Lab Objectives</h2>

<ul>
<li>Create and organise departmental OUs.</li>
<li>Create Active Directory user accounts.</li>
<li>Create departmental security groups.</li>
<li>Assign users to the correct groups.</li>
<li>Test domain authentication.</li>
<li>Verify security group membership.</li>
</ul>

<h2>Task 1: Creating Organisational Units (OUs)</h2>

1. Logged into Windows Server 2022 using the administrator account.
2. Opened Server Manager, selected Tools and opened Active Directory Users and Computers.
3. Right-clicked the domain <code>AD-DSLab.com</code> and selected New, followed by Organisational Unit.
4. Created a parent OU named <code>UK</code>.
5. Created four departmental OUs inside UK: IT, HR, Finance and Sales.

This provides a structured way to organise employees and manage departments within Active Directory.

<p align="center">
<img src="images/4-2-OUs.png" width="800" alt="UK Organisational Unit and departmental OUs">
</p>

<h2>Task 2: Creating Active Directory User Accounts</h2>

1. Right-clicked the relevant departmental OU and selected New, followed by User.
2. Entered the employee's first name, last name and username.
3. Configured a temporary password.
4. Selected <code>User must change password at next logon</code>.
5. Selected Finish to create the account.
6. Repeated the process for the remaining employees, placing each account in the correct departmental OU.

The first account I created was John Smith, who was added to the IT OU.

<p align="center">
<img src="images/4-3-john.png" width="800" alt="Creating John Smith's user account">
</p>

<p align="center">
<img src="images/4-4-john-it.png" width="800" alt="John Smith added to the IT OU">
</p>

<h2>Task 3: Creating Departmental Security Groups</h2>

1. Navigated to the relevant departmental OU in Active Directory Users and Computers.
2. Right-clicked the OU and selected New, followed by Group.
3. Entered the appropriate group name.
4. Set the group scope to <code>Global</code> and group type to <code>Security</code>.
5. Selected OK to create the group.
6. Repeated this for the remaining departments.

Using security groups makes it easier to manage departmental access without assigning permissions to individual users.

<p align="center">
<img src="images/4-5-created-security-group.png" width="800" alt="Creating departmental security groups">
</p>

<h2>Task 4: Assigning Users to Security Groups</h2>

1. Opened the relevant departmental security group.
2. Selected the Members tab and clicked Add.
3. Entered the required username and selected Check Names.
4. Selected OK to add the user to the group.
5. Repeated the process for the remaining employees.

For example, I added John Smith to the <code>IT-Department</code> security group.

<p align="center">
<img src="images/4-6-added.png" width="800" alt="Assigning users to departmental security groups">
</p>

<h2>Task 5: Verifying User Authentication and Group Membership</h2>

1. Started the Windows 11 virtual machine.
2. Signed in using John Smith's domain account.
3. Opened Command Prompt and entered <code>whoami</code> to confirm the logged-in account.
4. Entered <code>whoami /groups</code> to check the account's security group memberships.
5. Confirmed that John was a member of the <code>IT-Department</code> group.

This confirmed that the account could authenticate against the domain and had the correct departmental group membership.

<p align="center">
<img src="images/4-7-verify-john.png" width="800" alt="Verifying John Smith's domain account">
</p>

<p align="center">
<img src="images/4-8-group-verify.png" width="800" alt="Verifying IT departmental group membership">
</p>

<h2>Ticket Resolution</h2>

The employee accounts were successfully created and organised into their respective departmental OUs. Security groups were created and users were assigned to the correct groups. John Smith's domain login and group membership were also successfully verified using the Windows 11 client.

<h2>Skills Learnt</h2>

<ul>
<li>Creating and managing Active Directory OUs.</li>
<li>Creating and managing domain user accounts.</li>
<li>Configuring departmental security groups.</li>
<li>Managing user group memberships.</li>
<li>Testing domain authentication.</li>
<li>Verifying user permissions and group membership.</li>
</ul>


