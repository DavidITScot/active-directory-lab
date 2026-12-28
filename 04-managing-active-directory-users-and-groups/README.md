<h1>Lab 04: Managing Active Directory Users and Groups</h1>

<h2>📋 Lab Overview</h2>

Banana is a company expanding its operations into the United Kingdom and requires its Active Directory environment to be configured to support its growing workforce.

In this lab, I will organise the Active Directory environment by creating departmental Organisational Units (OUs), onboarding employees by creating user accounts and assigning them to the appropriate security groups. I will also verify user authentication and group membership to ensure access is managed correctly.

<h2>🎯 Lab Objectives</h2>
<ul>
<li>Create and organise departmental Organisational Units (OUs).</li>

<li>Create Active Directory user accounts for new employees.</li>

<li>Configure departmental security groups.</li>

<li>Assign users to their appropriate security groups.</li>

<li>Apply appropriate password settings for new user accounts.</li>

<li>Verify user authentication and security group membership.</li>
</ul>

<h2>🏢 Task 1: Creating Organisational Units (OUs)</h2>

To organise the company's Active Directory environment, I first logged into the Windows Server using my administrator credentials.

I opened <code>Server Manager</code>, navigated to <code>Tools</code> and selected <code>Active Directory Users and Computers</code>.

I right-clicked the domain <code>AD-DSLab.com</code>, selected <code>New</code> followed by <code>Organisational Unit</code> and created an OU named <code>UK</code>.

Within the UK OU, I created four departmental OUs to organise employees according to their respective departments:
<ul>
<li><code>IT</code></li>

<li><code>HR</code></li>

<li><code>Finance</code></li>

<li><code>Sales</code></li>
</ul>

This structure provides a centralised way to manage employees and departmental resources within Active Directory.

<p align="center">
  <img src="images/4-2-OUs.png" width="500" alt="UK Organisational Unit and departmental OUs">
</p>

<h2>👤 Task 2: Creating Active Directory User Accounts</h2>

With the departmental OUs created, I proceeded to onboard employees by creating individual Active Directory user accounts.

I right-clicked the appropriate departmental OU, selected <code>New</code> followed by <code>User</code> and entered the employee's information.

I assigned each employee a suitable username to use when logging into the domain.

<p align="center">
  <img src="images/4-3-john.png" width="500" alt="Creating the John Smith Active Directory user account">
</p>

When configuring the account password, I followed the company's password policy and selected <code>User must change password at next logon</code>. This ensures employees create their own password when logging in for the first time.

The first account created was <code>John Smith</code>, who was added to the IT departmental OU.

<p align="center">
  <img src="images/4-4-john-it.png" width="500" alt="John Smith successfully added to the IT organisational unit">
</p>

I repeated this process for the remaining employees, ensuring each user account was placed within the correct departmental OU.

<h2>🔐 Task 3: Creating Security Groups</h2>

Banana requires permissions to be managed across departments rather than assigned to individual employees. To support this, I created departmental security groups within Active Directory.

I navigated to the relevant departmental OU, right-clicked and selected <code>New</code> followed by <code>Group</code>.

I created the appropriate security group for the department, configuring the group type as <code>Security</code> and the group scope as <code>Global</code>.

<p align="center">
  <img src="images/4-5-created-security-group.png" width="500" alt="Creating a departmental Active Directory security group">
</p>

I repeated this process for the remaining departments to establish separate security groups for managing departmental access.

<h2>👥 Task 4: Assigning Users to Security Groups</h2>

Once the security groups had been created, I assigned employees to their corresponding departmental groups.

To do this, I opened the relevant security group, navigated to the <code>Members</code> tab and selected <code>Add</code> to locate and add the appropriate user accounts.

For example, I added <code>John Smith</code> to the <code>IT-Department</code> security group.

<p align="center">
  <img src="images/4-6-added.png" width="500" alt="Adding users to their departmental security groups">
</p>

I repeated this process for the remaining employees, ensuring each user was assigned to the correct departmental security group.

<h2>🔍 Task 5: Verifying User Authentication and Group Membership</h2>

To verify that the new user accounts were working correctly, I logged into the Windows 11 client machine using the credentials created for <code>John Smith</code>.

After successfully authenticating with the domain, I opened Command Prompt and used the following command to verify the logged-in account:
<ul>
<li><code>whoami</code></li>
</ul>

The command confirmed that John was successfully logged in using his Active Directory domain account.

<p align="center">
  <img src="images/4-7-verify-john.png" width="500" alt="Verifying John Smith's domain account using whoami">
</p>

I then used the following command to verify his security group membership:
<ul>
<li><code>whoami /groups</code></li>
</ul>

The output confirmed that John was a member of the <code>IT-Department</code> security group.

<p align="center">
  <img src="images/4-8-group-verify.png" width="500" alt="Verifying John Smith's IT departmental security group membership">
</p>

This confirmed that the user account was authenticating successfully and that the correct departmental security group membership had been applied.

<h2>🛠️ Skills Learnt</h2>
<ul>
<li>Structuring Active Directory environments using Organisational Units.</li>

<li>Creating and managing domain user accounts.</li>

<li>Configuring departmental security groups and group membership.</li>

<li>Applying password policies during user onboarding.</li>

<li>Managing users through Active Directory Users and Computers.</li>

<li>Verifying domain authentication and group membership using Windows Command Prompt.</li>

<li>Understanding role-based access control through security group management.</li>
</ul>


