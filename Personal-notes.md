### Protocole de Tests 17/05/2021:
- Test on platform with relative links based on parallel structure of
directories (platforms paths modified, games paths modified, copy element to the new stucture): perfect
- Test on platform with relative links bases on LaunchBox Structure: perfect
- Test with a rooted game: perfect
- Test with a game using relative links with the structure like (x:\Main Folder\[categ]\[System Name]): perfect

### Work in progress
- BugFix: Copy change status when done.
- Window migrate has a bigger height.
- Migrate is moved from contextual menu to menu "Plus".
- Migrate source destination modified to follow the algorithmm modification
- Migrate Modifications to have a sentence inviting to select
- ListPlatform: Keep element platform before modifications (will all paths)
- Change games paths: Rewrited KeepSubfolder Mode.
- Change games paths: Added possibility to remove part of folder.
- Change platform paths: Modified to support Theme Video
- Objet that contains platform paths uses Theme Video now (Enumerators modified).
- BugFix: In Modify platform paths, browse button reinitialize error now.
- New module for copy files from old paths to new paths... Available ONLY if you just modified a platform, option is disabled if not, there is a panel to see operations but user has nothing to do except click on proceed.
- Change game paths: Option to save state of Additionnal application.
- Change game paths: Code splitted and migration to asynchronous system.
- Change game paths: enhancement & correction for simulation (about visibility)
- Change game paths: split for "check" and "tomodify" booleans, one is only visual and used by simulation, the other is for the algorithm.
- Change game paths: tri alphabétique
- Change game paths: Remove games with no title.
- Change game paths: bugfixes on a boolean blocking modifications when media was good but not the application.
- Mise en place d'un système avec plusieurs possibilités de recherche de noms de fichier, mode strict.
- Modifications des algorithmes de recherche de fichier
- Sécurités pour la recherche sur les dossier d'images (sécurité sur le path, sécurité sur le répertoire)
- Sécurités pour predict (sécurité sur le path, sécurité pour le répertoire)
- Retrait de la méthode servant d'interface avec predict pour récupérer les cheats codes.
- Tout media dont le nom comporte la clé ID du jeu est récupéré
- New window to preview files before to copy with research
- Bugfix: PackMeRes, open tmp folder could not open the directory because of a comma in the path.
- Bugfix: PackMeRes, open cheat code with the embedded editor.

### Todo

- [ ] Game path modifier little bug about textbox and simulate button
- [x] Games Path modifier (asynchrone)
- [ ] ~~Change folders, try to avoid to create folder if empty content ?~~
- [ ] Split Models to have a "Core".
- [ ] Add a new mode for games paths 'Forced SubFolders', validity wrong if path point to the root for app folders and/or additionnal apps.
- [ ] Passer la configuration en json
