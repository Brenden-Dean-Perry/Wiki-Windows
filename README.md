# Windows
A wiki page dedicated to Windows operating system, providing information, tips, and resources for users to enhance their experience with Windows.

## Table of Contents
Below is a list of topics covered in this wiki page:
- [Basics](#basics): Covers useful Windows shortcuts, shortcut files, and startup apps.
- [Applications](Documentation/Applications.md): Provides information on managing and using applications in Windows, including Task Scheduler and automation.
- [Environment Variables](#environment-variables): Explains the different types of environment variables in Windows, including temporary, file-stored, and persistent variables.
- [Networking](Documentation/Networking.md): Covers accessing local network shares and applications, plus Remote Desktop.
- [Settings](Documentation/Settings.md): Discusses various settings and configurations available in Windows, including power management, system preferences, and customization options.
- [Extras](Documentation/Extras.md): Covers safe Registry Editor use and Windows icon-cache behavior.

## Basics
### Keyboard shortcuts
Use these shortcuts to open common Windows features and tools.

Common shortcuts include:
1. Run: Windows + R: Opens the Run dialog box, allowing you to quickly launch programs or open files and folders. You can run as administrator by pressing Ctrl + Shift + Enter after typing a command in the Run dialog box. Note: You can also use the Run dialog box to execute commands, open websites, and access system settings.
2. File Explorer: Windows + E: Opens File Explorer, providing quick access to your files and folders.
3. Desktop: Windows + D: Minimizes all open windows and shows the desktop.
4. Task View: Windows + Tab: Opens Task View, allowing you to switch between open applications and virtual desktops.
5. Search: Windows + S: Opens the search bar, allowing you to search for files, apps, and settings on your computer.
6. Task Manager: Press Ctrl + Shift + Esc to open the Task Manager, where you can monitor and manage running processes and applications.

### Shortcut files
Shortcut files are files that provide a quick way to access programs, files, or folders on your computer. 
They are typically represented by an icon and can be placed on the desktop, in the Start menu, or in other locations for easy access. Shortcuts act as pointers to the original files or programs, allowing users to launch them without navigating through the file system.

To create a shortcut file, right-click on the desired program, file, or folder, select "Create shortcut," and then place the shortcut in your preferred location. 
You can also customize the icon and name of the shortcut for better organization.
They are useful for quickly launching frequently used applications or accessing important files without navigating through multiple folders.

### Startup folder
To run a program or script automatically when you sign in, place a shortcut to it in your user Startup folder. Shortcuts in this folder run for your account when you sign in to Windows.

To open the current user's Startup folder:
1. Press Windows + R to open the Run dialog box.
2. Type `shell:startup` and press Enter.
3. Copy the shortcut of the program or script into the Startup folder.
4. Close the folder. The shortcut will run the next time you sign in.
