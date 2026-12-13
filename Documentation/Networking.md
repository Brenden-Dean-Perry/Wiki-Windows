# Networking

## Accessing Local Network Devices & Applications
To access local network devices on Windows, you can use the following methods:
1. File Explorer: Open File Explorer and click on "Network" in the left-hand pane. This will display a list of devices connected to your local network, such as computers, printers, and shared folders. You can double-click on a device to access its shared resources.
2. Run Command: Press Windows + R to open the Run dialog box, then type `\\<device_name>` or `\\<IP_address>` and press Enter. This will open a window displaying the shared resources of the specified device.
3. If you know the device's IP address, use it in a path or URL appropriate to the service you want to access. For example, a shared folder may be available at `\\192.168.1.100\SharedFolder`. A web application listening on port 8080 may be available at `http://192.168.1.100:8080`. The address format depends on the application or service.

## Remote Desktop
Remote Desktop lets you connect to and control another computer over a network. The Windows edition determines whether a PC can act as a host; Windows Home cannot accept incoming connections using the built-in Remote Desktop feature. Check the target PC's edition before following these steps.

To connect, Remote Desktop must be enabled on a supported target PC, and you need an account authorized to sign in. For access from outside your local network, use a VPN or Remote Desktop Gateway; do not expose Remote Desktop directly to the internet.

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
