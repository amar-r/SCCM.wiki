**Preview of the end result**

![Fig. 1](https://i.imgur.com/UsdX7wL.png)

**Note:** All changes are automatically saved when Console Builder is closed.  Being so, make sure to **backup the Console Rootfolder**.  You can find that folder in the console install directory. 

![Fig. 2 ConsoleRoot Folder Location](https://i.imgur.com/Q3jDbWk.png)

### Let's begin

1. On a machine that has the SCCM/ConfigMgr Console installed run the following in an elevated PowerShell window: 
`&$env:SMS_ADMIN_UI_PATH.Replace('i386','AdminUI.ConsoleBuilder.exe')`

2. Click File > Open > ConnectedConsole

   ![Fig. 3 Console Builder - ConnectedConsole](https://i.imgur.com/dnjt8YE.png)

3. On the bottom left of the window, select **Software Library**

   ![Fig. 4 Console Builder - Select Software Library](https://i.imgur.com/cv3KCws.png)

4. On the left pane, select **Applications**

   ![Fig. 5 Console Builder - Select Applications](https://i.imgur.com/gdYG1ja.png)

5. Click on the **Security** tab and then click **Add**

   ![Fig. 6 Console Builder - Applications/Security/Add](https://i.imgur.com/BzFIBOw.png)

6. Scroll down and select **SMS_TaskSequencePackage**

   ![Fig. 7 Console Builder - Applications/Security/Add/Select](https://i.imgur.com/qofOvgB.png)

7. Select **Read **and **ReadPolicy**, then click OK

   ![Fig. 8 Console Builder - Applications/Security/Add/Select/TaskSequence/Roles](https://i.imgur.com/VEVtxYJ.png)

8. Select the Queries tab and click on the query listed

   ![Fig. 9 Console Builder - Query Tab](https://i.imgur.com/hghC0po.png)

9. Select the Detail Panel tab and click Add TabPage
     - This will create a new tab called TabPage [No Title]
   
   ![Fig. 10 Console Builder - New TabPage](https://i.imgur.com/AAYV0JO.png)

10. Edit the Display Name for this tab > check **Run Query on this Tab** and click **Configure...**
     - For this instance, I use 'Referenced Task Sequences'. Feel free to name it however you'd prefer.

    ![Fig. 11 Console Builder - New Tab Properties](https://i.imgur.com/ad7MKoL.png)

11. Click the drop down and select **SMS_TaskSequencePackage**. Right-click on **Root **and select **New**

    ![Fig. 12 Console Builder - Query Settings](https://i.imgur.com/3K09KtN.png)

12. Select **SMS_TaskSequencePackage **for the Display Class.  Select **WQL** for the Query Language. Copy and Paste the following into the Query Field. 

    `SELECT DISTINCT tsp.* FROM SMS_ObjectContentExtraInfo content INNER JOIN SMS_TaskSequencePackageReference ts ON ts.RefPackageID = content.PackageID INNER JOIN SMS_TaskSequencePackage tsp ON tsp.PackageID = ts.PackageID INNER JOIN SMS_Application app ON app.LocalizedDisplayname = content.SoftwareName WHERE content.Softwarename = '##SUB:LocalizedDisplayName##'`

    ![Fig. 13](https://i.imgur.com/CkuG1HN.png)

13. Select the appropriate fields to display.  I prefer Name and Object Path.

    ![Fig. 14](https://i.imgur.com/yoqANRW.png)

14. Click OK and Exit Console Builder (it automatically saves the settings)
15. Open the SCCM/ConfigMgr console > Click Software Library > Applications and you'll see the newly created tab in the details pane after selecting an application

    ![Fig. 15](https://i.imgur.com/ZK5lAws.png)

16. Final Result
    
    ![Fig. 1](https://i.imgur.com/UsdX7wL.png)

### Congratulations! You've just added a new details tab in your SCCM/ConfigMgr console. Enjoy!
   