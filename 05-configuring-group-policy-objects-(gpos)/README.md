<h1>Lab 5: Configuring Group Policy Objects (GPO)</h1>

<h2>Task 1: Opening Group Policy Management</h2>
Firstly I went to tools 
Group Policy Management
Expanded the forest until I got to sales
### Pic 1

<h2>Task 2: Creating a Group Policy Object</h2>
right cliked the sales OU and clicked <code>Create a GPO in this domain and Link it here</code>
Gave the GPO an appopriate name <code>Sales-Department-Restrictions</code>
### Pic 2

<h2>Task 3: Configuring Group Policy Settingsd</h2>
I right cliked the newly created <code>Sales-Department-Restrictions</code> and cliked edit
I navigated down to the administrative template and clicked control panel to see different options
I clikced on <code>Prohibit access to Control Panel and PC settings</code> and enabled/applied this template
### Pic 3

<h2>Task 4: Applying Group Policy to the Windows 11 Client</h2>
Logged into the sales account <code>Emma Willson</code>
went into command prompt and updated the group policy with <code>gpupdate /force</code>
### Pic 4

<h2>Task 5: Testing the Group Policy</h2>
As Emma ive tried to open the control panel and was greeted with a restrictions message
###pic 5

<h2>Task 6: Verifying Applied Group Policies</h2>
i typed into the command line <code>gpresult /r</code>
this showed that the group policy has been applied 




