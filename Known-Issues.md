# Index

* [`ERR001`](#ERR001) - Mod Manager initializes file system without the encryption key while applying mods.

***

# `ERR001`

Mod Manager initializes file system without the encryption key while applying mods.

**Applies to**: Frosty Mod Manager 1.0.7 and its forks

**Vary with**: Loaded game

The Mod Manager you are using has a tiny oversight in its code. When launching game, it rebuilds the file system but *Oops*, manager completely forgets to bring the key. Because the key was left behind, Flammenwerfer cannot read the game files, so the magic fails. 

The defect is in Frosty codebase and affects vanilla as well as every fork derived from it. A mod author cannot work around it, and neither can Flammenwerfer Plugin. Games that encounter this issue are all marked as read-only in versions other than 1.0.7, so 1.0.6 family will not encounter this issue.

## Symptoms

Issue exists on both FsLocalizationPlugin and Flammenwerfer Plugin. Applying a mod that edit localized strings crash, and the log contains an error:

```
System.IO.InvalidDataException: Not valid REFL chunk.
   at FrostySdk.IO.EbxReaderRiff..ctor(Stream InStream, FileSystemManager fs, Boolean inPatched)
```

## Try
- Check if your fork have an update. They might have already noticed this and picked up the missing key!
- Contact your fork's maintainer to fix it, make sure to include link of this page: `https://github.com/shoushou1106/FrostyFlammenwerferPlugin/wiki/Known-Issues#ERR001`

## Fixing Guide & Deep Dive

This is written for developers. The bug exists in the vanilla codebase, so every fork inherits it.

### Fix

In `FrostyModManager/Windows/MainWindow.xaml.cs`, `launchButton_Click()`:

```diff
// https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostyModManager/Windows/MainWindow.xaml.cs#L611-L614
  Frosty.Core.App.FileSystemManager = new FileSystemManager(Config.Get<string>("GamePath", "", ConfigScope.Game));
  foreach (FileSystemSource source in ProfilesLibrary.Sources)
      Frosty.Core.App.FileSystemManager.AddSource(source.Path, source.SubDirs);
- Frosty.Core.App.FileSystemManager.Initialize();
+ Frosty.Core.App.FileSystemManager.Initialize(KeyManager.Instance.GetKey("Key1"));
```

That is the whole fix, it is safe for all profile. We recommend you read on to understand it, rather than just copy and leave.

To be continued.