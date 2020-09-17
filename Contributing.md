## IDE
You will need an IDE to help develop tStandalone. We recommend Visual Studio.

## Code patcher
___
**Current TEMPORARY steps for developer setup:**
* Pull the master branch

* [Install .NET Core 3.1 developer pack](https://dotnet.microsoft.com/download/visual-studio-sdks)

* Revalidate steam files, or have "Terraria_v1.4.0.5.exe" and "TerrariaServer_v1.4.0.5.exe" present in the steam dir

* Run the setup.bat

* Click the Setup button

**NOTE: The decompilation doesn't work on Mac or Linux. You need Windows.**
tStandalone uses tModLoader's code patcher. If you want to contribute to tStandalone, you will have to use this tool. We need to use a patches system, because we are not allowed to upload vanilla source code publicly. It also allows for relatively easy code maintenance. [Here's what the tool looks like](https://i.imgur.com/u9Yy1rl.png)

### Getting the tStandalone code for the first time
___
1. Clone this repository
2. Open setup.bat in the root folder
    * If setup.bat won't open, you must unblock all the files in the cloned repository
    * If you get an error that mentions File Cannot be Found, you might need to make sure `msbuild` is on your `PATH`. For a VS 2019 install, this should be in `C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\MSBuild\Current\Bin`, so add that to your `PATH`. If you don't know how to edit your `PATH`, google it. Make sure to restart setup.bat after editing your PATH for it to take effect.
3. Select your vanilla Terraria.exe (must be vanilla) ([See example](https://i.imgur.com/MccGyvB.png)) Remember that this needs to be the 1.4.0.5 version of Terraria.
4. Click on 'Setup' (top left button)
    * **Warning:** decompilation can take several hours to complete depending on your hardware. It's also likely that your computer **completely freezes** during the process, mainly once it hits NPC.cs It is recommended that you enable the 'Single Decompile Thread' option ([See example](https://i.imgur.com/6mBbZnQ.png)) if you don't have very high end hardware. It's unwise to even attempt a decompile if you have less than 8 GB RAM. Having an SSD, powerful CPU and a high amount of RAM will significantly speed up the decompilation process.
5. When decompilation is complete, verify that you have these folders:
    * src/decompiled/
    * src/Terraria/
    * src/tModLoader/
    * src/tStandalone/
6. To open up the tStandalone workspace, navigate to solutions/ and open tStandalone.sln

## Testing your Code
If you are testing bug fixes, simply debugging the WindowsDebug configuration is all that is required. Note that when you launch tStandalone.sln, LinuxRelease will be selected, you have to switch this each time you launch tStandalone.sln.

### Keeping your code up-to-date
___
**NOTE:** it is wise that you backup your edits before pulling latest patches, if you have any that you haven't committed yet. Applying the latest patches **will** delete any of your work not included in them.

1. Pull all newer commits from this repository
   * You should verify that you now have the latest patches, located in patches/
2. Open setup.bat in the root folder
3. Click on 'Regenerate Source' (bottom right corner)
   * After this process you can open solutions/tStandalone.sln as usual with the updated code

### Committing your changes
___
1. Open setup.bat in the root folder
2. Click on 'Diff x' where x is your workspace
    * Your workspace is tStandalone 99% of the time. If it isn't, we imply you know what you're doing.
3. Create a new commit to commit the patches/ folder
    * Before you push your commit, please check tModLoader's [contribution article](https://github.com/tModLoader/tModLoader/blob/master/CONTRIBUTING.md). Thanks.

### HELP! I accidentally committed on a wrong branch!
Simply stash changes and checkout.
___
1. Open in git shell/bash or whatever
2. Run `git stash save` or `git stash` (should default to save)
3. Run `git checkout -b xxxx`
    * Replace xxxx by branch name
    * Omit -b if not creating a new branch
4. Run `git stash pop`