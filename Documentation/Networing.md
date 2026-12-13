# Networking

## Accessing Local Network Devices & Applications
To access local network devices on Windows, you can use the following methods:
1. File Explorer: Open File Explorer and click on "Network" in the left-hand pane. This will display a list of devices connected to your local network, such as computers, printers, and shared folders. You can double-click on a device to access its shared resources.
2. Run Command: Press Windows + R to open the Run dialog box, then type `\\<device_name>` or `\\<IP_address>` and press Enter. This will open a window displaying the shared resources of the specified device.
3. IP Address: If you know the IP address of the device you want to access, you can enter it directly into the address bar of File Explorer or use the Run command as mentioned above. This works well for local deployments such as accessing a network-attached storage (NAS) device or a shared folder or locally running applications on another computer.
    - This can be useful if you have a local server or application running on another computer in your network and you want to access it from your own computer. You can use the IP address of that computer to connect to the application or service.

For example, if you want to access a shared folder on a computer with the IP address `192.168.1.100`, you can enter `\\192.168.1.100\SharedFolder` in the address bar of File Explorer or the Run dialog box.
Or if you have an application running on another computer in the local network, you can access it by entering `\\192.168.1.100\ApplicationName` or by specifying the port number if the application is running on a specific port, such as `\\192.168.1.100:8080`.

## Remote Desktop
Remote Desktop is a feature in Windows that allows users to connect to and control another computer over a network or the internet. It enables users to access their desktop, files, applications, and resources on a remote computer as if they were sitting in front of it.

To use Remote Desktop, you need to enable it on the target computer and have the necessary credentials (username and password) to log in. You can access Remote Desktop using the built-in Remote Desktop Connection application or third-party remote desktop software.

Steps to enable and use Remote Desktop:
1. Enable Remote Desktop on the target computer:
   - Open the Settings app and go to "System" > "Remote Desktop."
   - Toggle the switch to enable Remote Desktop.
   - Note the name of the computer, as you will need it to connect.

2. Connect to the target computer using Remote Desktop:
   - Open the Remote Desktop Connection application.
   - Enter the name of the target computer and click "Connect."
   - Enter your credentials (username and password) when prompted.

3. Once connected, you will see the desktop of the remote computer and can interact with it as if you were physically present.
