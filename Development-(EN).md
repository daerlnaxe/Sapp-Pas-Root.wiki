## Dependencies
- HashCalc (Hash Calculator)
- DxLocalTransf for copy core (testing) 
- DxTBoxCore (common wpf windows, some parts still in progress). Version compiled with 3.1.1 Compatibility package
- DxPaths - relative and hardware link makers (modification on algorithms because of previous bugs)
- Hermes - new system for log (still in progress and testing)

## Versions
### Alpha 2.0.1.0 (27/04/2021)
- Bugfixes on the part that modify paths of the games. Before you cannot change paths if there was a part containing the root path, now it's doesn't write if the root used equals the part to replace. 
- Show a circle for each path
- Copy between folders achieved.
- Manuals, musics, videos are in KeepSubFolder mode.

### Alpha 2.0.0.3 (09/03/2021)
- Corrections on the part to modify game paths:
  * Additionnal paths modified
  * Correction to verify path validity for Forced Mode
  * Various corrections

### 2.0.0.1 (Alpha)
- BugFix: Launchbox uses a 4.7.2 of Drawing.Common.dll DxTBoxCore uses 5.0.0. Recompilation of DxTBoxCore with a previous version of the Compatibility package (3.1.1) and installation of the nugget System.Drawing.Common for the plugin in 4.7.2 version.

### Alpha 2.0.0.0 (02/03/2021)
- Based on previous plugin created with Forms
- .Net Core/.Net Standard / WPF
- Migration methods for files added, this part is in testing.
- Use the lastet official plugin library of Launchbox.
- Use a hash calculator to verify files are same before to ask to the user what to do (if different) or pass.
- Use a hash calculator to verify if files are same after copy, except if size is null (fake files to have a library of games only based on material stuff).
- Can be used as Executable to simulate actions.