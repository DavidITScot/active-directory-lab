<h1>Lab 12: Troubleshooting Windows Client Issues</h1>

<h2>Support Ticket</h2>

<h3>Subject</h3>

Investigating common Windows workstation issues.

<h3>Request Description</h3>

An employee at Banana Ltd has reported issues with their Windows 11 workstation. IT has been asked to investigate the device using built-in Windows troubleshooting tools and check for any potential problems.

<h2>Lab Overview</h2>

In this lab, I used several built-in Windows tools to investigate a workstation. I checked system information, running processes, network connectivity, Windows services and system event logs.

<h2>Lab Objectives</h2>

<ul>
<li>Review Windows system information.</li>
<li>Check running processes and resource usage.</li>
<li>Test network connectivity.</li>
<li>Review Windows services.</li>
<li>Investigate system events and errors.</li>
<li>Understand how built-in tools can help troubleshoot workstation issues.</li>
</ul>

<h2>Task 1: Checking System Information</h2>

1. Logged into the Windows 11 workstation.
2. Right-clicked the Start menu and selected System.
3. Reviewed the device specifications, including the processor, installed RAM and Windows version.
4. This information can help IT identify potential hardware or compatibility issues when troubleshooting a workstation.

Checking System Information shows the RAM and CPU etc. This lets us see hardware and if anything is underperforming for instance more RAM needed due to low RAM.

<p align="center">
<img src="images/12-1-system.png" width="800" alt="Windows System Information">
</p>

<h2>Task 2: Investigating Running Processes</h2>

1. Pressed <code>CTRL + ALT + DEL</code> and selected Task Manager.
2. Reviewed the running processes, paying particular attention to CPU, Memory and Disk usage.
3. Checked whether any applications were using excessive resources, which could affect workstation performance.
4. If an application becomes unresponsive, Task Manager can be used to end the process.
5. No unusual resource usage or problems were identified.

Using task manager helps determine if any program is unresponsive or if over threshold for CPU, Memory and Disk Usage etc.

<code>Note: Avoid ending unfamiliar Windows processes, as this could affect the operating system or other applications.</code>

<p align="center">
<img src="images/12-2-task-manager.png" width="800" alt="Task Manager">
</p>

<h2>Task 3: Checking Network Connectivity</h2>

1. Opened Command Prompt.
2. Entered <code>ipconfig</code> to review the network configuration.
3. Used the <code>ping</code> command to test connectivity to the domain controller.
4. Received four successful replies, confirming that the workstation could communicate with the server.
5. Entered <code>nslookup AD-DSLab.com</code> to check DNS name resolution.
6. Confirmed that the domain name resolved correctly.

Checking network connectivty helps determine if a machine can communicate with other devices 

<h2>Task 4: Checking Windows Services</h2>

1. Searched for Services using the Windows search bar.
2. Reviewed the list of services and their current status.
3. Checked the Print Spooler service, which is responsible for managing print jobs.
4. Confirmed that the service was running.

Checking services can help IT identify whether a background service has stopped and is affecting a Windows feature or application.

<p align="center">
<img src="images/12-3-servcies.png" width="800" alt="Windows Services">
</p>

<h2>Task 5: Reviewing Windows Event Viewer</h2>

1. Right-clicked the Start menu and selected Event Viewer.
2. Expanded Windows Logs and selected System.
3. Reviewed the recorded system events.
4. Double-clicked an event to view further information, including its description and details.

Event Viewer helps IT investigate system errors, warnings and other events that could explain problems with a workstation.

<p align="center">
<img src="images/12-4-logs.png" width="800" alt="Windows Event Logs">
</p>

<h2>Task 6: Final Verification</h2>

1. Reviewed the results from each troubleshooting tool.
2. Confirmed that network connectivity and DNS resolution were working correctly.
3. Checked that no unusual resource usage or service issues were identified.
4. No problems were found with the workstation during this investigation.

<h2>Ticket Resolution</h2>

The Windows 11 workstation was checked using several built-in troubleshooting tools. System information, running processes, network connectivity, Windows services and event logs were reviewed. No issues were identified during the investigation.

<h2>Skills Learnt</h2>

<ul>
<li>Using Windows System Information.</li>
<li>Investigating processes and resource usage with Task Manager.</li>
<li>Testing network connectivity using Command Prompt.</li>
<li>Checking DNS resolution using NSLookup.</li>
<li>Reviewing Windows services.</li>
<li>Investigating system events using Event Viewer.</li>
<li>Using built-in Windows tools to troubleshoot client devices.</li>
</ul>




