# AddOnManager
AddOnManager is an AddOn that helps you manage AddOns for Alibre. 

## Installation
An installer is available here: https://github.com/bolsover/AlibreAddOnManager/releases/tag/V1.5 
All the user needs to do is run the installer and restart Alibre. At the time of writing, the latest version is 1.5.
Once installed, you can find AddOnManager in the AddOns menu.
![image.png](image.png)

## Usage
With the AddOnManager, you can install, update, and uninstall AddOns for Alibre. The AddOnManager can also be used to update to later versions.
![image_2.png](image_2.png)

## AddOn Manager
The Installed tab provides a view of user installed AddOns, Name, Version, Status, DLL type and installation location.
Selecting an individual AddOn provides additional information such as GUID author and a brief description of the AddOn. 
The GUID is the reference to the AddOn usually found under 'Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Alibre Design Add-Ons' in the PC registry.
![image_3.png](image_3.png)
Tracked AddOns can be disabled, enabled and uninstalled from the Installed tab.
To disable, enable or uninstall an AddOn, select the AddOn and click the appropriate button.
![image_4.png](image_4.png)
Then, apply the changes or remove selected action to cancel a pending change.
<br>
Install from File, allows the user to install a prepackaged AddOn from an archive.

## Available AddOns
The Available tab allows the user to browse AddOns available in an online or local catalogue.
![image_6.png](image_6.png)
The default catalogue is located at https://github.com/bolsover/bolsover.github.io/tree/main/AlibreAddOns/index.json
<br>Users can maintain their own local or remote catalogues; the manager maintains the last 10 visited catalogues which are available via the drop-down,
The available tab provides information on the AddOn name, Publisher, Version and a brief descriptive summary.
<br>
To install or update an available Addon simply select the AddOn and click the Install/ Update button.
![image_7.png](image_7.png)
Click OK and Apply Changes. You will be prompted to confirm the installation. 
![image_8.png](image_8.png)
Having confirmed the changes you will be presented with a prompt to allow the AlibreAddOnManager.Helper.exe make the required changes.
The elevated permission is required because the manager has to write to the registry and copy files to the Program Data directory.
You are then presented with a dialog prompting you to close Alibre for the changes to be applied. DO NOT cancel this dialog or the changes will not be applied.
![image_9.png](image_9.png)
Close and restart Alibre after which the new AddOn wil be available for use.
<br>
Restarting Alibre is unavoidable because Alibre only reads AddOn information on startup.

