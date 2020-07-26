Uninstallation - Assuming default distro name of "kWSL" - Adjust this to reflect your distro name:

- First make sure there's no open files; terminate the instance:

  ``wslconfig /t kWSL``

- Unregister and Remove the Distro:

  ``%TEMP%\LxRunOffline.exe ui -n kWSL ``

- Remove Desktop Shortcuts (One console and one RDP config file)

- Remove Scheduled Task (Name of your distro)
