# Environment Variable
Environment variables are dynamic values that can affect the way running processes behave on a computer. 
They can store information such as file paths, system settings, and user preferences.

When programs are executed, they can access these environment variables to determine how they should operate. 
When you set an environment variable during programming (for example, inside a running script, an app, or a terminal session), it is stored in the RAM (volatile memory) allocated to that specific process.

You can also set persistent environment variables that are stored in the system registry and can be accessed by any process or application running on the computer.
For example, the PATH variable is a persistent environment variable that specifies the directories where executable files are located.

See [PATH (Special Environment Variable)](#path-special-environment-variable) for more information on the PATH variable.

## Three Types of Environment Variables
1. Temporary Environment Variables: These are set during a terminal session and are only available for that session and any child processes spawned from it. Once the terminal is closed, the variable will no longer be accessible.
1. File Stored Environment Variables (Project-Specific .env files): These are stored in a local .env file (excluded from Git) and loaded into the process memory at startup. They are commonly used for managing secrets and configuration settings in application development.
1. Persistent Environment Variables: These are stored in the Windows Registry and can be accessed by any process or application running on the computer. They persist across system reboots and user sessions, making them useful for configuring system-wide settings or providing consistent values for applications.

### 1. Temporary Environment Variables

Below is 
```powershell
$env:API_KEY = "12345"
```

Note: Setting variables in code almost always modifies only the current process and any child processes it spawns.

When you set an environment variable in a terminal session, it is only available for that session and any child processes spawned from it. Once you close the terminal or end the session, the variable will no longer be accessible.

### 2. File Stored Environment Variables (Project-Specific .env files)

When developing apps, hardcoding secrets or manually setting OS variables gets tedious. Most developers store variables in a local .env file (excluded from Git) and load them into the process memory at startup:
```env
# .env file
DATABASE_URL=postgres://user:pass@localhost:5432/mydb
API_KEY=12345
```

Examples of loading .env files in different programming languages:
• Python: Use python-dotenv (`load_dotenv()`) or run via `uv run --env-file .env script.py`.
• Node.js: Built-in support via `node --env-file=.env app.js`.
• Rust: Use the dotenvy crate (`dotenvy::dotenv().ok();`).

### 3. Persistent Environment Variables

Setting persistent environment variables in Windows allows you to define variables that are available system-wide or for specific users. These variables are stored in the Windows Registry and can be accessed by any process or application running on the computer.

Note: These variables will persist across system reboots and user sessions, making them useful for configuring system-wide settings or providing consistent values for applications. 

Be cautious when modifying persistent environment variables, as incorrect changes can affect system behavior or application functionality.
Also, you should not store sensitive information in persistent environment variables, as they can be accessed by any process running on the system and may be visible to other users.

Below are the steps to set persistent environment variables in Windows using PowerShell.

This will set the variable for the current user. 
``` powershell
setx VARIABLE_NAME "value"
```

<u>Note:</u> Using `setx` will not affect the current session. You need to open a new command prompt or PowerShell window to see the changes.

If you prefer using the Windows GUI, here are the steps to set persistent environment variables:

To view environment variables:
1. Press Windows + R to open the Run dialog box.
2. Type `sysdm.cpl` and press Enter to open the System Properties window.
3. Go to the "Advanced" tab and click on "Environment Variables."
4. Here, you can see both user-specific and system-wide environment variables.

To create or modify an environment variable:
1. In the Environment Variables window, click "New" to create a new variable or select an existing variable and click "Edit" to modify it.
2. Enter the variable name and value, then click "OK" to save the changes.

### PATH (Special Environment Variable)
The PATH environment variable is a system variable that allows you to run executable files from the command line without specifying their full path. 

It contains a list of directories that the operating system searches for executable files along with the command you type in the terminal. 
When you enter a command, the system looks through the directories listed in the PATH variable to find the corresponding executable file.

To view the current PATH variable:
1. Press Windows + R to open the Run dialog box.
2. Type `cmd` and press Enter to open the Command Prompt.
3. Type `echo %PATH%` and press Enter. This will display the directories included in the PATH variable.

You can also view using powershell by typing `Get-ChildItem Env:Path` in the PowerShell window and pressing Enter. This will list the directories included in the PATH variable.
```powershell
$env:Path -split ";"
```

To add a directory to the PATH variable:
1. Press Windows + R to open the Run dialog box.
2. Type `sysdm.cpl` and press Enter to open the System Properties window.
3. Go to the "Advanced" tab and click on "Environment Variables."
4. In the "System variables" section, find and select the "Path" variable, then click "Edit."
5. Click "New" and add the directory you want to include.
6. Click "OK" to save the changes.