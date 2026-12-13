# Applications

## Task Scheduler
The Task Scheduler is a built-in Windows utility that allows you to automate tasks and schedule them to run at specific times or events. 
It provides a way to create and manage tasks that can perform various actions, such as launching programs, sending emails, or executing scripts.

With Task Scheduler, you can automate repetitive tasks, improve productivity, and ensure that important actions are performed consistently without manual intervention.

Steps to create a task in Task Scheduler:
- Open Task Scheduler by searching for it in the Start menu or using the Run dialog (Windows + R) and typing "taskschd.msc".
- In the Task Scheduler window, click on "Create Basic Task" or "Create Task" to start the task creation process.
- Follow the prompts to specify the task name, description, trigger (when the task should run), and action (what the task should do).
- Review the settings and click "Finish" to create the task. The task will now be scheduled to run according to the specified trigger and action.
- You can also manage existing tasks by selecting them in the Task Scheduler Library, where you can edit, disable, or delete tasks as needed.

We can also create tasks using PowerShell commands, which provides more advanced options and flexibility for task automation.
```powershell
# Example PowerShell command to create a scheduled task
Register-ScheduledTask -Xml (Get-Content "C:\path\to\task.xml" | Out-String) -TaskName "Task Name"
```

Here is a standard Windows Task Scheduler XML template that runs a PowerShell script daily at 9:00 AM.
```xml
<?xml version="1.0" encoding="UTF-16"?>
<Task version="1.2" xmlns="http://microsoft.com">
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
      <Arguments>-NoProfile -ExecutionPolicy Bypass -File "C:\Scripts\Backup.ps1"</Arguments>
      <WorkingDirectory>C:\Scripts</WorkingDirectory>
    </Exec>
  </Actions>
</Task>
```

This XML template can be saved as a .xml file and imported into Task Scheduler to create the scheduled task. You can customize the script path, trigger time, and other settings as needed.

There also exists third-party programs that can help you manage and create scheduled tasks with more advanced features and user-friendly interfaces or through code. 

For example, in C#, you can use the Task Scheduler Managed Wrapper library to create and manage tasks programmatically.


## MSIX and MSIX Packaging Tool
MSIX is a modern packaging format for Windows applications that provides a more efficient and secure way to distribute and install software. 
It is designed to replace older formats like MSI and AppX, offering benefits such as improved installation performance, better security, and easier application management.

MSIX packages can be created using tools like the MSIX Packaging Tool or Visual Studio, and they can be deployed through various methods, including Microsoft Store, Intune, or other enterprise deployment solutions. 
Often, MSIX packages are used for distributing applications in a more streamlined and manageable way, especially in enterprise environments where application deployment and updates need to be controlled and monitored.

Note: The MSIX Packaging Tool is really just a repackaging tool that allows you to convert existing application installers into the MSIX format.
This is useful for legacy applications that may not have been originally designed for MSIX packaging, allowing them to be distributed and installed using the modern MSIX format.
<u>It is not a tool for creating MSIX packages from scratch, but rather for converting existing installers into the MSIX format.</u>