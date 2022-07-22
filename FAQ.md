## FAQ
1. NMSCoordinates says "No save files found!"
   - Try setting the save file path at File --> Select Save Folder --> Manually Select
 
2. Why are my screenshots not displaying?
   - Try setting the screenshot directory at Tools --> Screenshots --> Set Screenshot Path

3. Travel Mode is not showing on the Save Files tab.
   - You have to enable it. Go to Tools --> Travel Mode --> Show then click the checkbox Travel Mode to Enable.

4. How do I check for deleted Terminus Locations?
   - After Travel Mode is Enabled, it records all Terminus destinations. If you click the Check Locations button, this compares the current save list with the previous list that was recorded earlier when you enabled Travel Mode. If any of those locations were missing, NMSC stores them in the locbackup_deleted.txt file.

5. Does NMSCoordinates have to run in the background for the changes to work in-game?
   - NO. NMSCoordintes edits your JSON save file to the location you choose and clears portal interference the same way. 

6. I messed up and now I want to revert back to an older save what do I do?
   - All saves are backed up on the startup of NMSC in the backup\saves directory. Use one of these ways:
     1. Go to File --> Open Backup Folder then open saves directory. These are your saves in .zip files savebackup(slot)(date-time).zip or nms-backup(date-time).zip
     2. Use Save File Manager at File --> Save File Manager. Simply remove what you don't want on the right and replace with the left.
