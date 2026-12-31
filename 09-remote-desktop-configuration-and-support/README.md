<h1>Lab 09: Remote Desktop Configuration and Support</h1>

<code>Note: Always follow company policies when configuring Remote Desktop. This lab uses a Windows 11 VM to connect to Windows Server 2022, as I did not have enough memory available for another VM. This is for demonstration purposes only.</code>

<h2>Support Ticket</h2>

<h3>Subject</h3>

Configuring Remote Desktop access for IT support.

<h3>Request Description</h3>

Banana Ltd wants its IT support team to be able to remotely access servers when carrying out administrative tasks. The IT Manager has requested that Remote Desktop is enabled on the Windows Server 2022 domain controller and that authorised IT staff can connect remotely.

<h2>Lab Overview</h2>

This lab focuses on enabling Remote Desktop on Windows Server 2022, configuring user permissions and testing a remote connection from a Windows 11 client.

<h2>Lab Objectives</h2>

- Enable Remote Desktop.
- Configure user permissions.
- Check Windows Firewall rules.
- Configure Remote Desktop logon permissions.
- Test a remote connection.

<h2>Task 1: Enabling Remote Desktop</h2>

1. I opened Server Manager and selected Local Server.
2. I located Remote Desktop next to <code>SCO-DC-01</code> and enabled <code>Allow remote connections to this computer</code>.
3. I applied the changes.

<p align="center">
<img src="images/9-1-enabled.png" width="800" alt="Remote Desktop enabled">
</p>

<h2>Task 2: Configuring Remote Desktop Permissions</h2>

1. Opened the Remote Desktop settings and selected <code>Select Users</code>.
2. Clicked Add and entered John Smith's domain account.
3. Vverified the account and added him to the Remote Desktop users list.

<p align="center">
<img src="images/9-2-john.png" width="800" alt="John added to Remote Desktop users">
</p>

<h2>Task 3: Checking Windows Firewall</h2>

1. Searched for <code>Windows Defender Firewall with Advanced Security</code>.
2. Opened Inbound Rules and located the Remote Desktop rules.
3. Checked that the TCP and UDP rules were enabled.

<p align="center">
<img src="images/9-3-firewall-rules.png" width="800" alt="Remote Desktop firewall rules">
</p>

<h2>Task 4: Finding Server Details</h2>

1. Opened Command Prompt on the server.
2. Entered <code>hostname</code> to find the server name.
3. Entered <code>ipconfig</code> to identify the server's IPv4 address.

<h2>Task 5: Configuring Logon Permissions</h2>

1. Attempted to connect from Windows 11 using John Smith's domain account, but the connection was unsuccessful.
2. On the server, I opened Run and entered <code>secpol.msc</code>.
3. Navigated to <code>Local Policies > User Rights Assignment</code>.
4. Opened <code>Allow log on through Remote Desktop Services</code> and added <code>Remote Desktop Users</code>.
5. Applied the changes and attempted the connection again, which was successful.

<h2>Task 6: Verifying the Connection</h2>

1. Confirmed that I could access and interact with the Windows Server desktop using John's account.
2. Disconnected from the Remote Desktop session.
3. Returned to the server and disabled Remote Desktop once testing was complete.

<p align="center">
<img src="images/9-4-connected.png" width="800" alt="Successful Remote Desktop connection">
</p>

<h2>Ticket Resolution</h2>

Remote Desktop was configured on Windows Server 2022. After investigating the connection issue, I updated the logon permissions to allow members of Remote Desktop Users to connect. John was then able to access the server remotely.

<h2>Skills Learnt</h2>

- Configuring Remote Desktop.
- Managing user access permissions.
- Checking Windows Firewall rules.
- Configuring Local Security Policy.
- Troubleshooting remote connections.
- Remotely accessing Windows Server.



