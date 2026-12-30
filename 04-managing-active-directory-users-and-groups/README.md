<h1>Lab 04: Managing Active Directory Users and Groups</h1>

<h2>Support Ticket</h2>

<h3>Subject</h3>

Onboarding new employees and setting up departmental access.

<h3>Request Description</h3>

Banana Ltd is expanding its operations into the United Kingdom and requires new employees to be added to its Active Directory environment.

The IT Manager has requested that user accounts are created for employees across several departments. Each employee needs to be placed in the correct Organisational Unit (OU) and assigned to their relevant departmental security group.

<h3>Required Action</h3>

Create the requested employee accounts, organise them into their respective departmental OUs and assign them to the appropriate security groups.

<h2>📋 Lab Overview</h2>

Banana Ltd is expanding its operations into the United Kingdom and requires its Active Directory environment to be organised to accommodate new employees.

In this lab, I will create departmental Organisational Units, set up user accounts for new employees and assign them to the appropriate security groups. I will then test the accounts using a Windows 11 client to confirm that users can log in successfully and have the correct group memberships.

<h2>🎯 Lab Objectives</h2>

<ul>
<li>Create and organise departmental Organisational Units (OUs).</li>
<li>Create Active Directory user accounts for new employees.</li>
<li>Create departmental security groups.</li>
<li>Assign users to their appropriate security groups.</li>
<li>Configure password settings for new user accounts.</li>
<li>Test domain authentication and verify security group membership.</li>
</ul>

<h2>🏢 Task 1: Creating Organisational Units (OUs)</h2>

To organise the company's Active Directory environment, I first logged into Windows Server 2022 using my administrator account.
1. Opened <code>Server Manager</code> and selected <code>Tools</code>.
2. Opened <code>Active Directory Users and Computers</code>.
3. Right-clicked the domain <code>AD-DSLab.com</code> and selected <code>New</code> followed by <code>Organisational Unit</code>.
4. Created a parent OU named <code>UK</code>.
5. Within the UK OU, created four departmental OUs:
<ul>
<li><code>IT</code></li>
<li><code>HR</code></li>
<li><code>Finance</code></li>
<li><code>Sales</code></li>
</ul>

This provides a structured way of organising employees by department and makes it easier to manage users within Active Directory.

<p align="center">
  <img src="images/4-2-OUs.png" width="500" alt="UK Organisational Unit and departmental OUs">
</p>

<h2>👤 Task 2: Creating Active Directory User Accounts</h2>

With the departmental OUs in place, I moved on to creating user accounts for the new employees.
1. Right-clicked the relevant departmental OU.
2. Selected <code>New</code> followed by <code>User</code>.
3. Entered the employee's first name, last name and username.
4. Selected <code>Next</code> and configured a temporary password.
5. Selected <code>User must change password at next logon</code> to ensure employees set their own password when logging in for the first time.
6. Selected <code>Finish</code> to create the account.
The first account I created was <code>John Smith</code>, who was assigned to the IT departmental OU.

<p align="center">
  <img src="images/4-3-john.png" width="500" alt="Creating the John Smith Active Directory user account">
</p>

<p align="center">
  <img src="images/4-4-john-it.png" width="500" alt="John Smith successfully added to the IT organisational unit">
</p>

I repeated these steps for the remaining employees, making sure each account was created within the correct departmental OU.

<h2>🔐 Task 3: Creating Security Groups</h2>

To make departmental access easier to manage, I created separate security groups for each department rather than managing permissions for individual employees.
1. Opened <code>Active Directory Users and Computers</code>.
2. Navigated to the relevant departmental OU.
3. Right-clicked the OU and selected <code>New</code> followed by <code>Group</code>.
4. Entered the appropriate group name.
5. Set the group scope to <code>Global</code>.
6. Set the group type to <code>Security</code>.
7. Selected <code>OK</code> to create the group.
<p align="center">
  <img src="images/4-5-created-security-group.png" width="500" alt="Creating a departmental Active Directory security group">
</p>

I repeated this process for the remaining departments, creating separate security groups to organise employees according to their department.

<h2>👥 Task 4: Assigning Users to Security Groups</h2>

Once the departmental security groups had been created, I assigned each employee to their corresponding group.
1. Opened the relevant departmental security group.
2. Navigated to the <code>Members</code> tab.
3. Selected <code>Add</code> to locate the required user account.
4. Entered the username and selected <code>Check Names</code>.
5. Selected <code>OK</code> to add the user to the group.
For example, I added <code>John Smith</code> to the <code>IT-Department</code> security group.

<p align="center">
  <img src="images/4-6-added.png" width="500" alt="Adding users to their departmental security groups">
</p>

I repeated these steps for the remaining employees, ensuring everyone was assigned to the correct departmental security group.

<h2>🔍 Task 5: Verifying User Authentication and Group Membership</h2>

After creating the accounts and assigning group memberships, I used my Windows 11 client to check that everything was configured correctly.
1. Started the Windows 11 virtual machine.
2. Signed in using the credentials created for <code>John Smith</code>.
3. Confirmed that the domain account authenticated successfully.
4. Opened Command Prompt and entered the following command to identify the logged-in account:
<pre><code>whoami</code></pre>

The output confirmed that I was successfully logged in using John's Active Directory domain account.

<p align="center">
  <img src="images/4-7-verify-john.png" width="500" alt="Verifying John Smith's domain account using whoami">
</p>
5. Entered the following command to check the account's security group memberships:
<pre><code>whoami /groups</code></pre>

The output confirmed that John was a member of the <code>IT-Department</code> security group.

<p align="center">
  <img src="images/4-8-group-verify.png" width="500" alt="Verifying John Smith's IT departmental security group membership">
</p>

This confirmed that the account could authenticate against the domain and that the expected security group membership was present.

<h2>🛠️ Skills Learnt</h2>

Through this lab, I gained practical experience creating and managing Active Directory user accounts, organising employees into departmental Organisational Units and configuring Global Security Groups.

I also gained experience onboarding domain users, configuring initial password requirements and verifying authentication and group membership using Windows Command Prompt.


