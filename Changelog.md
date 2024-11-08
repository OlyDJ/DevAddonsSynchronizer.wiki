DAS v1.1.3

- Fixed bug where Zip file is not created while synchronizing any Installed add-on.
- Removed Redo panel for some operators.

DAS v1.1.2

- Removed "Show User Addons" button to follow Blender guidelines. Only user add-ons can be edited from now on.
- Added "Show keymap shortcuts" option (just for fast access). Those two buttons are blue.
- Added "Custom N-Side panel label" option to Preferences (seems to be annoying large labels?).
- Added auto-backup to Recents list, in order to reload them if DAS was uninstalled and installed again (Because User directory is removed). - The backup location must be always the same for this to work. It is named "das_recents_backup.json", and it is located at "extensions" folder.
- Fixed bug where add-on version is wrong if that add-on was updated outside DAS.
- Fixed Shortcuts bug, where when uninstalling DAS only 1 of them is unregistered.
- Added missing reports to operators.
- Fixed minor bug.

DAS v1.1.1

- Fixed initial recents list. That's on me!

DAS v1.1.0

- Code cleaned.
- Added "Editable text files" list to "Edit .py file". Now it shows a menu with all editable text files and its sizes, just select one and press Ok, and you will find it in Text Editor.
- 3DView install shortcuts now are for entire Blender UI.
- Added more info to toolkits and buttons.
- Enhanced user interface.
- Fixed bug where add-on version label is wrong in popups
- Fixed Repositories menu showing when it is not meant to

DAS v1.0.5

- Changed way zip is created. Now it uses Blender extensions command.
- Fixed Tooltips not showing in "Default, "Edit" and "Open" buttons.

DAS v1.0.4

- Fixed bug where target zip filename is ".zip" in Windows. (Now it takes the name of the folder)

DAS v1.0.3

- Added shortcuts properly based on system platform: for Windows and linux is Ctrl+U and Ctrl+Alt+U, and for MacOS is OSKey+U and OSKey+Alt+U. (So there is no need to change the shortcut for Windows and Linux users)

DAS v1.0.2

- Added add-on name and version to "Update add-on" button.
- Fixed bug where if Blender Extensions have not been synchronized yet (so there is no "blender.org" folder) it shows an error when installing DAS.
- Removed useless popup when installing an add-on for the first time.

DAS v1.0.1

- Moved license to GPL3 to fit Extensions Guidelines.

DAS v1.0.0

- Initial version.





![Source](https://github.com/user-attachments/assets/3e189778-f95f-4e1f-98d7-7ec57925e725)
![Target](https://github.com/user-attachments/assets/3f2becde-0fbb-4d08-bed2-331857fabf12)
