# Applications

## Task Scheduler
The Task Scheduler is a built-in Windows utility that allows you to automate tasks and schedule them to run at specific times or events. 
It provides a way to create and manage tasks that can perform various actions, such as launching programs, sending emails, or executing scripts.

With Task Scheduler, you can automate repetitive tasks, improve productivity, and ensure that important actions are performed consistently without manual intervention.

![Task Scheduler Create Task](../Assets/Task-Scheduler-Create-Task.png)

Steps to create a task in Task Scheduler:
- Open Task Scheduler by searching for it in the Start menu or using the Run dialog (Windows + R) and typing "taskschd.msc".
- In the Task Scheduler window, click on "Create Basic Task" or "Create Task" to start the task creation process.
- Follow the prompts to specify the task name, description, trigger (when the task should run), and action (what the task should do).
    
![Task Scheduler Create Task General](../Assets/Task-Scheduler-Create-Task-General.png)
    
![Task Scheduler Create Task Trigger](../Assets/Task-Scheduler-Create-Task-Trigger.png)

![Task Scheduler Create Task Action](../Assets/Task-Scheduler-Create-Task-Action.png)
- Review the settings and click "Finish" to create the task. The task will now be scheduled to run according to the specified trigger and action.
- You can also manage existing tasks by selecting them in the Task Scheduler Library, where you can edit, disable, or delete tasks as needed.

![Task Scheduler Task Post Creation](../Assets/Task-Scheduler-Post-Task-Creation.png)
![Task Schedule Task](../Assets/Task-Scheduler-Individual-Task.png)
We can also create tasks using PowerShell commands, which provides more advanced options and flexibility for task automation.
```powershell
# Example PowerShell command to create a scheduled task
Register-ScheduledTask -Xml (Get-Content "C:\path\to\task.xml" | Out-String) -TaskName "Task Name"
```

This XML example defines a daily 9:00 AM trigger. Before importing it, replace the example start date, account, and script path with values for your setup. Save the XML using the encoding declared below, or update the declaration to match the file.
```xml
<?xml version="1.0" encoding="UTF-16"?>
<Task version="1.2" xmlns="http://schemas.microsoft.com/windows/2004/02/mit/task">
  <RegistrationInfo>
    <Author>DOMAIN\User</Author>
    <Description>Runs a daily PowerShell backup script.</Description>
  </RegistrationInfo>
  <Triggers>
    <CalendarTrigger>
      <StartBoundary>2026-12-13T09:00:00</StartBoundary>
      <Enabled>true</Enabled>
      <ScheduleByDay>
        <DaysInterval>1</DaysInterval>
      </ScheduleByDay>
    </CalendarTrigger>
  </Triggers>
  <Principals>
    <Principal id="Author">
      <UserId>DOMAIN\User</UserId>
      <LogonType>InteractiveToken</LogonType>
      <RunLevel>LeastPrivilege</RunLevel>
    </Principal>
  </Principals>
  <Settings>
    <MultipleInstancesPolicy>IgnoreNew</MultipleInstancesPolicy>
    <DisallowStartIfOnBatteries>false</DisallowStartIfOnBatteries>
    <StopIfGoingOnBatteries>false</StopIfGoingOnBatteries>
    <AllowHardTerminate>true</AllowHardTerminate>
    <StartWhenAvailable>true</StartWhenAvailable>
    <RunOnlyIfNetworkAvailable>false</RunOnlyIfNetworkAvailable>
    <Enabled>true</Enabled>
    <Hidden>false</Hidden>
    <RunOnlyIfIdle>false</RunOnlyIfIdle>
    <ExecutionTimeLimit>PT1H</ExecutionTimeLimit>
  </Settings>
  <Actions Context="Author">
    <Exec>
      <Command>powershell.exe</Command>
      <Arguments>-NoProfile -File "C:\Scripts\Backup.ps1"</Arguments>
      <WorkingDirectory>C:\Scripts</WorkingDirectory>
    </Exec>
  </Actions>
</Task>
```

Save the XML as a .xml file and import it into Task Scheduler. Replace the sample account, date, and script paths first; customize other settings as needed.

You can add `-ExecutionPolicy Bypass` when needed. It sets the execution policy for that PowerShell process only and may not override policy enforced by an administrator. Use it only when permitted by your organization's policy.

There also exists third-party programs that can help you manage and create scheduled tasks with more advanced features and user-friendly interfaces or through code. 

For example, in C#, you can use the Task Scheduler Managed Wrapper library to create and manage tasks programmatically.


## MSIX and MSIX Packaging Tool
MSIX is a Windows app package format for distributing and installing applications. It is not a universal replacement for MSI or AppX; suitability depends on the application and deployment needs.

Visual Studio can create MSIX packages, and the MSIX Packaging Tool can convert existing desktop installers into MSIX packages. Packages can be deployed through the Microsoft Store, Intune, or other enterprise deployment solutions.