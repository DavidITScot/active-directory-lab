<h1 align="center">Section 3: Additional IT Support Skills</h1>

<h1>Lab 13: Basic PowerShell Fundamentals</h1>

<h2>Support Ticket</h2>

<h3>Subject</h3>

Performing basic system checks using PowerShell.

<h3>Request Description</h3>

The IT department requires basic system and network checks to be carried out on a company workstation. The technician must use PowerShell to retrieve system information, check network connectivity, review running processes and inspect Windows services.

<h2>Lab Overview</h2>

This lab covers basic PowerShell commands used to gather system information and assist with common IT support tasks.

<h2>Lab Objectives</h2>

- Retrieve computer and operating system information.
- Check network configuration and connectivity.
- View running processes and CPU usage.
- Check the status of Windows services.

<h2>Task 1: Checking Computer Name and System Information</h2>

1. Opened PowerShell on the Windows 11 workstation.
2. Entered <code>hostname</code> to display the computer's hostname.
3. Entered <code>systeminfo</code> to retrieve information about the computer, including the operating system and hardware details.
4. Reviewed the information displayed in PowerShell.

This is useful when troubleshooting issues involving Windows versions, hardware specifications and identifying workstations.

<p align="center">
<img src="images/13-1-info.png" width="800" alt="Computer and system information">
</p>

<h2>Task 2: Checking Network Configuration and Connectivity</h2>

1. Entered <code>ipconfig /all</code> to view detailed network adapter information.
2. Reviewed the IP addresses, default gateway and DNS configuration.
3. Used the <code>ping</code> command to test network connectivity.
4. Noticed that Ethernet 2 was disconnected because I had disconnected the internet connection.
5. Identified reconnecting the internet as the next troubleshooting step.

These commands help identify network configuration problems and determine whether a device can communicate with other devices.

<p align="center">
<img src="images/13-2-network.png" width="800" alt="Network configuration and connectivity">
</p>

<h2>Task 3: Viewing Running Processes</h2>

1. Entered <code>Get-Process</code> to display the processes currently running on the workstation.
2. Reviewed the list of processes and their resource usage.
3. Entered <code>Get-Process | Sort-Object CPU -Descending</code> to display processes ordered by CPU usage, with the highest first.
4. Used PowerShell documentation to understand how the sorting command works.

This is useful when investigating slow computers or applications that may be using excessive CPU resources.

<p align="center">
<img src="images/13-3-system.png" width="800" alt="Running processes and CPU usage">
</p>

<h2>Task 4: Checking Windows Services</h2>

1. Entered <code>Get-Service</code> to display the Windows services installed on the workstation.
2. Reviewed the service names and their current status.
3. Used <code>Get-Service -Name Spooler</code> to check the Print Spooler service individually.
4. Reviewed the output to confirm the service status.

This is useful when troubleshooting service-related problems. For example, checking the Print Spooler can help investigate issues where users are unable to print.

<p align="center">
<img src="images/13-4-spooler.png" width="800" alt="Print Spooler service information">
</p>

<h2>Ticket Resolution</h2>

Completed basic system and network checks using PowerShell. Retrieved computer information, reviewed network configuration, inspected running processes and checked the status of the Print Spooler service.

<h2>Skills Learnt</h2>

- Basic Windows PowerShell commands.
- Retrieving system and operating system information.
- Checking network configuration and connectivity.
- Viewing running processes and CPU usage.
- Checking Windows service status.
- Using PowerShell documentation to understand commands.
