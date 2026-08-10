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

## Fix

The bug exists in the vanilla codebase, so every fork inherits it. In [`FrostyModManager/Windows/MainWindow.xaml.cs`](https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostyModManager/Windows/MainWindow.xaml.cs) -> [`launchButton_Click()`](https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostyModManager/Windows/MainWindow.xaml.cs#L606):

```diff
// https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.6.4/FrostyModManager/Windows/MainWindow.xaml.cs
// https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostyModManager/Windows/MainWindow.xaml.cs
// FrostyModManager/Windows/MainWindow.xaml.cs
// This fix applies to 1.0.6 ~ 1.0.7

 public partial class MainWindow : FrostyWindow
 {
     // L283, your version may not have this
-    private FileSystemManager fs;
+    private FileSystemManager fs => Frosty.Core.App.FileSystemManager;

     private void FrostyWindow_FrostyLoaded(object sender, EventArgs e)
     {
         // L323-L327, your version may not have this
-        fs = new FileSystemManager (gamePath);
-        foreach (FileSystemSource source in ProfilesLibrary.Sources)
-            fs.AddSource(source.Path, source.SubDirs);
-        fs.Initialize();
     }

     private void launchButton_Click(object sender, RoutedEventArgs e)
     {
         // L611-L614
-        Frosty.Core.App.FileSystemManager = new FileSystemManager(Config.Get<string>("GamePath", "", ConfigScope.Game));
-        foreach (FileSystemSource source in ProfilesLibrary.Sources)
-            Frosty.Core.App.FileSystemManager.AddSource(source.Path, source.SubDirs);
-        Frosty.Core.App.FileSystemManager.Initialize();
     }
}
```

That's it, it is safe for all profile. Its recommend to read on and understand it, rather than just copy and leave.

## Deep Dive


---
THIS PART IS DEPRECATED

### 1. The Base - How Frosty read EBX

Newer Frostbite games (use `EbxReaderV2` and `EbxReaderRiff`) do not store type information inside each EBX file. They keep one shared table `SharedTypeDescriptors.ebx`, and the EBX files reference it. Frosty loads that table from [`FileSystemManager.memoryFs`](https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostySdk/Managers/FileSystemManager.cs#L106) built during startup by calling `FileSystemManager.Initialize()`.

| `EbxVersion` | Reader | Use shared table |
|---|---|---|
| Even, except 6 | `EbxReader` | No |
| Odd | `EbxReaderV2` | Yes |
| 6 | `EbxReaderRiff` | Yes |
> Visualized from 1.0.7 [CreateReader()](https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostySdk/IO/EbxReader.cs#L567-L570)

### 2. The Key - How Frosty decrypt EBX

The memoryFs comes from the game's `initfs`. [`FileSystemManager`](https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostySdk/Managers/FileSystemManager.cs) populates it in [`Initialize()`](https://github.com/CadeEvs/FrostyToolsuite/blob/79b9bb61a46170bdae2ed571a1e765d17c684273/FrostySdk/Managers/FileSystemManager.cs#L120) -> [`LoadInitfs()`](https://github.com/CadeEvs/FrostyToolsuite/blob/79b9bb61a46170bdae2ed571a1e765d17c684273/FrostySdk/Managers/FileSystemManager.cs#L284)

```csharp
// https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostySdk/Managers/FileSystemManager.cs#L120-L124
public void Initialize(byte[] key = null)
{
    ProcessLayouts();
    LoadInitfs(key); // Here
}

// https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostySdk/Managers/FileSystemManager.cs#L284-L351
private void LoadInitfs(byte[] key, bool patched = true)
{
    // Locate the initfs file ...
    
    using (DbReader reader)
    {
        DbObject initfs = reader.ReadDbObject(); // Read initfs file as DbObject
        
        // For games require a key e.g. NFS Heat, FIFA, Anthem
        if (ProfilesLibrary.IsLoaded(/* Known encrypted games */))
        {
            byte[] buffer = initfs.GetValue<byte[]>("encrypted");
            if (buffer != null)
            {
                if (key == null)
                    return; // Return without actually loading anything, causing memoryFs being empty.
                
                // Decrypt the initfs and load it into memoryFs ...
            }
        }

        // For games doesn't require a key e.g. DAI, SWBF2, PvZGW2
        if (initfs != null)
        {
            // Read unencrypted initfs and load it into memoryFs ...
        }
    }
    if (memoryFs.ContainsKey("__fsinternal__"))
    {
        // Read nested initfs(fsinternal) as DbObject

        if (obj.GetValue<bool>("inheritContent"))
            LoadInitfs(key, patched: false); // Pass the key and recursive reading nested initfs
        }
    }
}
```

For unencrypted games, `LoadInitfs()` load `initfs` into `memoryFs` whatever the key is. So unencrypted games can and will indeed pass a null key in. But encrypted games must pass a vaild key, otherwise `LoadInitfs()` cannot load anything and return with a empty `memoryFs`, then `SharedTypeDescriptors.ebx` is unavailable to every reader that asks for it.

### 3. The Survivor - Why only Flammenwerfer and FsLocalization Loader are the unlucky ones?

Across the whole Frosty repo, only three custom action handlers read an EBX asset while applying mod, and two of them ship inside `TestPlugin` which is a example template. Every other handler only works with RES or CHUNK data, which does not call EBX reader or writer.

### 4. The Exception - Why only 1.0.7 affected

This issue has existed since the first commit, which was when Frosty became open source. Frosty 1.0.6 family contains the same bug and the same shared table logic. But it avoids by simply set all `EbxReaderV2` games into read only. `EbxReader` games survive because it never reads shared table. Let's pull back the table:

| `EbxVersion` | Reader | Use shared table |
|---|---|---|
| Even, except 6 | `EbxReader` | No |
| Odd | `EbxReaderV2` | Yes |
| 6 | `EbxReaderRiff` | Yes |
> Visualized from 1.0.7 [CreateReader()](https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostySdk/IO/EbxReader.cs#L567-L570)

And more real data:

| Game | Read Only | Requires Key | Use FsLoc Format | `EbxVersion` | Reader | Added in |
|---|---|---|---|---|---|---|
| Dragon Age: Inquisition | No | No | No | 2 | `EbxReader` | 1.0.3alpha |
| FIFA 17 | No | No | No | 2 | `EbxReader` | 1.0.3alpha |
| Need for Speed (16) | No | No | Yes | 2 | `EbxReader` | 1.0.3alpha |
| Plants vs Zombies Garden Warfare 2 | No | No | Yes | 2 | `EbxReader` | 1.0.4.3 |
| STAR WARS Battlefront II | No | No | Yes | 4 | `EbxReader` | 1.0.3alpha |
| FIFA 18 | No | Yes | No | 4 | `EbxReader` | 1.0.3alpha4 |
| Need for Speed Heat | No | Yes | Yes | 4 | `EbxReader` | 1.0.6 (Unknown Alpha) |
| FIFA 20 | No | Yes | No | 5 | `EbxReaderV2` | 1.0.5.7 |
| Anthem | Yes | Yes | No | 5 | `EbxReaderV2` | 1.0.5 |
| Plants vs Zombies: Battle for Neighborville™ | Yes | Yes | Yes | 5 | `EbxReaderV2` | 1.0.5.8 |
| Dead Space | Yes | Yes | No | 6 | `EbxReaderV2` | 1.0.7 |
| Dragon Age: The Veilguard | Yes | Yes | No | 6 | `EbxReaderRiff` | 1.0.7 (Unofficial Only) |
| Need for Speed Unbound | Yes | Yes | Yes | 6 | `EbxReaderRiff` | 1.0.7 |

In 1.0.6 family, the only exception is FIFA 20, which don't use FsLoc format, so the issue never happens. `EbxReaderRiff` is introduced in 1.0.7, only 1.0.7 and its forks attempts to mod other games using `EbxReaderV2` and `EbxReaderRiff`, and expose the bug.

### 5. The History - Where did it started

The keyless call in [`launchButton_Click()`](https://github.com/CadeEvs/FrostyToolsuite/blob/c9da4d26ae741a3a02ac7732ccd75f308b256ded/FrostyModManager/Windows/MainWindow.xaml.cs#L533) is older than the public repository. It appears in the first open source commit, [`c9da4d2`](https://github.com/CadeEvs/FrostyToolsuite/commit/c9da4d26ae741a3a02ac7732ccd75f308b256ded) of 02.21.2022, which is the unfinished work in progress of 1.0.6 (Alpha 5). To continue tracing, earlier versions are inspected here.

#### 1.0.3alpha4 (Earliest I can found)
From the very start, Editor always initializes the FileSystem with correct key in the SplashWindow and keep for the entire instance.
The Editor builds its `FileSystemManager` once at startup, **with the key**, and keeps it for the session. 