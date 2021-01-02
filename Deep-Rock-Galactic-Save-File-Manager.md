** Even if you already know what this app does, check the latest patch notes at the bottom **

This utility is to help people who have both the Steam version of Deep Rock Galactic, and the Windows App Store version of Deep Rock Galactic.  I am not a member of Coffee Stain Studios, Coffee Stain Publishing, or Ghost Ship Games...I'm not a member of any of the organizations involved with producing and selling Deep Rock Galactic.  They deserve all credit for the game.  This is simply a utility to help with transferring save files.  Go to https://www.deeprockgalactic.com/ to learn more about their wonderful cooperative game!
***
As they (the Windows App Store version and the Steam version) are not generally crossplay compatible, one could have times when they want to use the Steam version, and other times (perhaps because different friends have different versions of the game, eg Steam, Xbox, Windows App store, etc) they may want to use the Windows App Store version.  This utility is to make it as easy as possible to switch back and forth, and to keep your save file up to date, no matter which version you decide to play with at any given moment.  The app is written so that, after you set its options and click "Execute", it writes out a file that it attempts to load every time it starts up, so that it will remember your settings for you for the future.  In order to get it to work, you need to know where your Steam version's save files are, where your Windows App Store version's files are, and where you would choose for yourself where to put any files the utility will be creating for backup purposes.  This Reddit guide offers help to understand the process, and give you guidance to figuring out where your Steam version save file folder is, and where your Windows App Store version save file folder is.  
https://www.reddit.com/r/DeepRockGalactic/comments/e7hptr/how_to_transfer_your_steam_save_to_windows_10_and/

You will need to provide the paths to the folders where the save files themselves are located.
![This screenshot shows sample folders with sample save files inside them.](https://github.com/jtfalco/Utils/blob/master/DRGSaveFileManager/screencap%20folders.JPG)

For my example, my Steam folder is at
C:\Program Files (x86)\Steam\steamapps\common\Deep Rock Galactic\FSD\Saved\SaveGames
and my "Xbox folder" (Windows App Store save file folder) is at 
C:\Users\(My Windows User Name)\AppData\Local\Packages\CoffeeStainStudios.DeepRockGalactic_496a1srhmar9w\SystemAppData\wgs\000901FDEFCFDD53_882901006F2042808DB0569531F199CB\23398F77EF4F41269A35810359AE7417
When you first start the application, there will likely be red boxes around the textboxes for the folder locations.  This is to indicate that there is not a folder that exists on your computer at that path.
You can set a given folder location by clicking on the button with ellipsis to the right of a text box mentioning a folder and using the folder picker to pick the appropriate folder.  If you don't see the files during this part, that's ok, the folder picker only shows you the folders involved.  After you have picked a folder, its textbox should no longer have a red rectangle around it.  After you have picked all three folders, the Execute button on the lower right should be enabled.  Once you click that button, it will save the options you've picked in the app (the 3 folders, and which Radio Button you've selected, if any.)  It will back up any existing save files you have in the locations you provided (putting them into a subfolder of the Backup Folder you picked,) and, based on which radio button you've picked, it will do one of (currently) ten things (or none of them, if you haven't picked a radio button.  Even so, it will still have saved its configuration for later, and it will still copy the files to the backup folder for you.)
1. Copy Newer over Older takes the newer save file between your Windows Store App save file, and your Steam version save file, and copies that over the older file between those.
2. Copy Older over Newer takes the older save file and copies it over the newer save file.
3. Copy Steam over Xbox/Windows-store-app copies the Steam version save file over the Windows Store App version save file. This method doesn't care about which version is newer or older.
4. Copy Xbox/Windows over Stream copies the Windows Store App version save file over the Steam version save file. This method doesn't care about which version is newer or older.
5. Copy Newest Backup Saves copies save files created in the most recent, before you clicked the Execute button, backup subfolder in your backups folder for the Steam version, for the Windows App Store version, or for both, as indicated.
6. See #5
7. See #5
8. Select a Backup Date + Time... is like 5, except this time, you select a subfolder (instead of automatically using the latest one.)
9. See 8
10. See 8

***

The Execute button, once clicked, tends to take less than a second to complete its work.  It does not have anything coded in to give you feedback that it is working or done.  It may be possible, if you manage to click it twice in the same second, that you could cause the app to not perform its task when it would have otherwise succeeded.  From what I understand of the code, it seems unlikely this would cause any harm--I believe it would simply close itself when it tried to back up the existing files before it got around to doing its main work.  My recommendation is to check the folders and files yourself to be sure that they were modified at the correct times.  The app uses a method of copying files through Windows that also copies the "created" and "last edited" times for the files.  If you try to "copy your newest backup saves" when you have no backup saves, the app crashes, which just closes itself.

Whichever of those options you choose, the resultant files in each folder should have the correct name, and, as the file formats themselves are the same, and Deep Rock Galactic works with those files, it should work whichever way you go.  Please, let me know, if something doesn't work as expected!

** Latest Patch Notes **
I updated the verbiage around one of the versions of DRG that this app copies save files for.  Now, all references are to the Windows App Store.  Before you run the latest app, if you've run it before, you can copy your application.config file from the previous release of the app over to this one, but, if you do, you'll want to change 'XboxFolder=' to 'WindowsAppStoreFolder='.