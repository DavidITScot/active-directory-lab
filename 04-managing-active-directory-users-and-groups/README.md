<h1>Lab 4: Managing Active Directory Users & Groups</h1>
<h2>Lab Overview</h2>
The company <code>Banana</code> is looking to expand their operations into the United Kingdom and need their active directory managed with new Orgisational Units and need their staff onboarded onto the server with users being in a correct security group and I have been hired to do this

<h2>Lab Objectives</h2>

<h2>Task 1: Creating Organisational Units (OUs)</h2>
Fristly, I would enter my crendentails onto the server and go to the server manager 
I would go to tools and click Active Directory Users and Computers
Then right click the domain name <code>AD-DSLab.com</code> and click new -> Orginisational Unit and put <code>UK</code> and then put the following OUs inside the UK OU <code>IT</code><code>HR</code><code>Finance</code><code>Sales</code>
###pic 2

<h2>Task 2: Creating Active Directory User Accounts</h2>
To add users to OUs I would right click the department the employee will be employed as and click new user and fill out the employees information correctly, given them a sutiable login name 
###pic 3
note: use companys policy to fill out password
Make the password that will let the employee log into for the first time, I make sure that the <code>User must change password at next logon</code> is ticked. 
John is now added as a user to the IT departementm
repeat for the other employees
###pic 4

<h2>Task 3: Creating security groups</h2>
Bananas want permissions to be managed for multiple users instead of indivudally and asked for security groups to be administered.
To do this I went onto the IT OU and clciked new -> group and filled in the details 
###pic 5

<h2>Task 4: Adding users to secuirty groups</h2>
To assigin indivudlas to the correct secuirty groups 
double click on the secuity group you want to add the indivual to, go to the members section and add the indivudal i.e. John Smith from the It deparment into the IT secuirty group, repeat for other depoartments
###pic 6

<h2>Task 5: Verifying Domain User Authenitcation, User & Group membership</h2>
Enter as other user and type in the username and password created 
using the command prompt we can see john has loggoed in sucesffuly and used the <code>whoami</code> to make sure
###pci 7
by using <code>whoami \groups</code> we can see John is part of the IT-Department secuirty group
###pic8





