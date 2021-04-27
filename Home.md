## Features (description in progress):
- You can change all the paths used by the platform just by specify a root.
- You can change paths used by games to follow your modification after modified the paths used by the platform.
    * Test if games has paths corresponding to what it should be have.
    * A big cross or tick if game has all paths corrects.
    * Show a circle for each path to help to understand why game is not ok.
- You can copy games, images, manuals, musics, videos between two folders.
    * Ask if conflict and size or hash are differents.
    * Pass automatically if hash are the same.
    * Verification after copy.

## Versions
### 2.0.1.0 27/04/2021
- Bugfixes on the part that modify paths of the games. Before you cannot change paths if there was a part containing the root path, now it's doesn't write if the root used equals the part to replace. 
- Show a circle for each path
- Copy between folders achieved.

### 2.0.0.3 (Alpha)
- Corrections on the part to modify game paths:
  * Additionnal paths modified
  * Correction to verify path validity for Forced Mode
  * Various corrections

### 2.0.0.1 (Alpha)
- BugFix: Launchbox uses a 4.7.2 of Drawing.Common.dll DxTBoxCore uses 5.0.0. Recompilation of DxTBoxCore with a previous version of the Compatibility package (3.1.1) and installation of the nugget System.Drawing.Common for the plugin in 4.7.2 version.

### 2.0.0.0 (Alpha)
- Based on previous plugin created with Forms
- .Net Core/.Net Standard / WPF
- Migration methods for files added, this part is in testing.
- Use the lastet official plugin library of Launchbox.
- Use a hash calculator to verify files are same before to ask to the user what to do (if different) or pass.
- Use a hash calculator to verify if files are same after copy, except if size is null (fake files to have a library of games only based on material stuff).
- Can be used as Executable to simulate actions.