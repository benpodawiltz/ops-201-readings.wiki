# Windows Registry Demystified

**What is it?** 
~a database wherer Windows and many programs store thier configuration settings. Available to edit the registry to enable hidden features an open "registry hacks"

## How does it work?
1. Collection of several databases
2. Each Windows user account also has its oven user-name specific settings
3. WIN10/7 registry settings stored in files under C:\Windows\System32\Config
4. Each user has its own NTUSER.dat file that contain user specific keys in C:\Windows\Users\Name directory ****cannot edit these files directly****
5. Windows checks the registry for automatically stored data to find config settings
6. If you change a program's settings it will change the settings in registry
7. When you sign out of your PC/shutdown its saves the state of the registry to the disk
8. Contains folders like "keys" and "values"
9. Made up of multiple groups of keys/values ['current_user or local_machine']
10. Groups called "hives"
11. Introduced in Win3.1 used only  for ceratin types of software.
12. Registry can be used by all programs and bring together settings otherwise scattered
13. Not all programs store thier settings in the registry i.e. config files Application Data Folder

## Why you might want to edit the registry
1. Most users will never need to touch the registry
2. Registry Editor - included with Windows
3. Big messy database
4. Utilize registry hacks found online
5. Other Settings available in ***Groups Policy*** or ***Professional editions of Windows***


## Is it safe?
1. It is not dangerous if you know what you are doing
2. If you half hazardly delete or change things you could mess up system config
3. ___RECOMMEND BACKING UP REGISTRY___  before editing 

## How to edit?
1. Open Registry Editor Application
2. WIN + R > regedit > enter
3. Start menu > regedit.exe > enter
4. User Account Control prompt 
5. Navigate to whatever key you need to modify in the left pane
6. Registry hack will tell you where to go
7. WIN 10 you can copy and paste into the Registry Editors address bar > Enter
8. Double click to change a value
9. Right click to create a new value in right pane
10. Create new keys (folders)
11. Click OK to save changes and close
12. Reboot your PC/ Log out and back in for change to take effect

### Other things you can do in registry
1. Edit by downloading and running .reg files, contains a change applied when run
2. Only from sources you trust
3. Text files ~ so right click and open in Notepad
4. Make your own registry hack files
5. .reg file can contain multiple differnt settings so you couldcreate a .reg file that auto applies all your favorite regitry hacks and config tweak to a Windows PC when you run it

## Cool hacks for you!
1. Display message at sign in
2. Enable Windows Defender"s secret crapware blocker - scans for malware in background
3. Clean up your messy context menu - manually remove items
4. Add any app to your desktops context menu
5. Add "open with notepad" to context menu for all files
6. Stop other user's from shutting down your PC
7. Block user accounts from running specific apps
8. Make your taskbar buttons always swithch ot the last active window
9. Disable WIN 10 lock screen
10. Add "take ownership" to the context menu
11. Disable Aero Shake minimizing of Windows
12. Get the old volume control back on WIN 10
13. Change the Manufacturere name of your PC
14. Remove the "3D" objects folder from This PC on WIN 10
15. Remove folders from this pc on WIN 10
16. Remove One Drive form File Explorer on WIN 10
17. Disable the "low disk space" check
18. Stop Windows for m adding "-shortcut" to new shortcuts
19. Disable SMBv1 on WIN7 for security

[Source: https://www.howtogeek.com/370022/windows-registry-demystified-what-you-can-do-with-it/]
