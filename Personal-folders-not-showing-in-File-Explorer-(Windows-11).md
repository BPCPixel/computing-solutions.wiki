# Description
The default user folders (Downloads, Pictures, Videos, Documents, etc.) disappeared from the File Explorer navigation panel in Windows. Attempting to pin these folders to Quick Access either did nothing or resulted in errors.

# Symptoms
* Downloads, Images, Videos, and other folders did not appear in the left navigation panel.
* Clicking “Pin to Quick Access” did nothing.
* Explorer no longer showed user folders under “This PC.”

<img width="783" height="521" alt="Captura de pantalla 2025-12-18 180006" src="https://github.com/user-attachments/assets/85409367-a3b3-4ffa-8340-7297788fd533" />

# Likely Cause
A corruption issue in the File Explorer cache for Quick Access and user folder paths. This type of error commonly occurs after crashes, updates, or incorrect shutdowns.

# Method that worked for me: Reset Quick Access cache

1. Press: Windows + R

1. Type: %AppData%\Microsoft\Windows\Recent\AutomaticDestinations

1. Delete all files inside the folder

1. Restart File Explorer or reboot Windows immediately

# Result
User folders can be pinned, displayed, and managed normally again within File Explorer.

<img width="1015" height="601" alt="Captura de pantalla 2025-12-18 185504" src="https://github.com/user-attachments/assets/77c9d993-5a8b-490b-990c-f8864a985e7f" />


# Notes
This issue can repeat if the system shuts down abruptly. Always shut down Windows properly to avoid cache corruption.
