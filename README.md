# Windows
A wiki page dedicated to Windows operating system, providing information, tips, and resources for users to enhance their experience with Windows.

## Windows Commands
Windows commands are a set of instructions that can be executed in the Windows operating system to perform various tasks. These commands can be run in the Command Prompt, PowerShell, or other command-line interfaces.

Helpful Windows commands include:
1. Run: Windows + R: Opens the Run dialog box, allowing you to quickly launch programs or open files and folders. You can run as administrator by pressing Ctrl + Shift + Enter after typing a command in the Run dialog box. Note: You can also use the Run dialog box to execute commands, open websites, and access system settings.
2. File Explorer: Windows + E: Opens File Explorer, providing quick access to your files and folders.
3. Desktop: Windows + D: Minimizes all open windows and shows the desktop.
4. Task View: Windows + Tab: Opens Task View, allowing you to switch between open applications and virtual desktops.
5. Search: Windows + S: Opens the search bar, allowing you to search for files, apps, and settings on your computer.
6. Task Manager: Press Ctrl + Shift + Esc to open the Task Manager, where you can monitor and manage running processes and applications.

## Shortcut files
Shortcut files are files that provide a quick way to access programs, files, or folders on your computer. 
They are typically represented by an icon and can be placed on the desktop, in the Start menu, or in other locations for easy access. Shortcuts act as pointers to the original files or programs, allowing users to launch them without navigating through the file system.

To create a shortcut file, right-click on the desired program, file, or folder, select "Create shortcut," and then place the shortcut in your preferred location. 
You can also customize the icon and name of the shortcut for better organization.
They are useful for quickly launching frequently used applications or accessing important files without navigating through multiple folders.

## Launch Folder
When you want to run a program or script automatically when your computer starts, you can place a shortcut to that program in the "Launch" folder. 
The Launch folder is a special folder in Windows that contains shortcuts to programs that are set to run at startup.

To access the Launch folder, you can follow these steps:
1. Press Windows + R to open the Run dialog box.
2. Type "shell:startup" and press Enter. This will open the Launch folder.
3. Copy the shortcut of the program or script you want to run at startup and paste it into the Launch folder.
4. Close the Launch folder. The next time you start your computer, the program or script will automatically run.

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

## Registry Editor
The Registry Editor is a powerful tool in Windows that allows users to view and modify the Windows registry, which is a hierarchical database that stores configuration settings and options for the operating system and installed applications.

Applications and system components use the registry to store settings, preferences, and other important information. 
The Registry Editor provides a graphical interface for navigating and editing the registry.

Often, users may need to use the Registry Editor to troubleshoot issues, customize settings, or enable/disable certain features. However, it is important to exercise caution when using the Registry Editor, as making incorrect changes can lead to system instability or malfunction.

The registry can sometimes cache settings, so it is recommended to back up the registry before making any changes.

## Icon.db
icon.db is a database file used by Windows to store icon cache information.

This icon cache allows Windows to quickly display icons for files, folders, and applications without having to load them from their original locations each time.

If the icon cache becomes corrupted or outdated, it can lead to issues such as incorrect or missing icons. In such cases, you may need to rebuild the icon cache by deleting the icon.db file and restarting your computer.

Windows will automatically recreate the icon.db file and rebuild the icon cache when you restart your computer.

You can find the icon.db file in the following location:
`C:\Users\<YourUsername>\AppData\Local\`

## Power Management
Power management in Windows refers to the features and settings that allow users to control how their computer uses power.

You can access power management settings by going to the Control Panel or Settings app. Some common power management options and settings include:

- Sleep: Puts the computer into a low-power state while keeping your session in memory.
- Hibernate: Saves the contents of your memory to the hard drive and then powers off the computer.
- Shut down: Turns off the computer completely.
- Turn off display: Saves power by turning off the display after a period of inactivity. You may also disable this feature if you want the display to remain on at all times.
- Adjust power plan: Allows you to customize settings for when the computer is plugged in or running on battery.

## MSIX
MSIX is a modern packaging format for Windows applications that provides a more efficient and secure way to distribute and install software. 
It is designed to replace older formats like MSI and AppX, offering benefits such as improved installation performance, better security, and easier application management.

MSIX packages can be created using tools like the MSIX Packaging Tool or Visual Studio, and they can be deployed through various methods, including Microsoft Store, Intune, or other enterprise deployment solutions. 
Often, MSIX packages are used for distributing applications in a more streamlined and manageable way, especially in enterprise environments where application deployment and updates need to be controlled and monitored.