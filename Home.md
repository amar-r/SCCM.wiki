###  Using Console Builder to build a tab to view Referenced Task Sequences for Applications

![Fig. 1](https://i.imgur.com/UsdX7wL.png)

### Let's begin

**Note:** All changes are automatically saved when Console Builder is closed.  Being so, make sure to **backup the XmlStorage folder**.  You can find that folder in the console install directory. 

![Fig. 2 XmlStorage Folder Location](https://cdn-images-1.medium.com/max/800/1*izWL5enE0r-1mg2QShZnVA.png)


**Step 1: Open Console Builder as admin**

On a machine that has the SCCM/ConfigMgr Console installed run the following: 
`&$env:SMS_ADMIN_UI_PATH.Replace('i386','AdminUI.ConsoleBuilder.exe')`

