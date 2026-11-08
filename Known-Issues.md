# Index

* [`ERR001`](#ERR001) - Mod Manager reinitializes the file system without the encryption key while applying mods.

***

# `ERR001`

Mod Manager reinitializes the file system without the encryption key while applying mods.

**Applies to**: Frosty Mod Manager 1.0.7 and its forks

**Varies by**: Loaded game

The Mod Manager you are using has a tiny oversight in its code. When launching the game, it rebuilds the file system, but *Oops*, the manager completely forgets to bring the key. Because the key was left behind, Flammenwerfer cannot read the game files, so the magic fails. 

The defect is in the Frosty codebase and affects vanilla as well as every fork derived from it. A mod author cannot work around it, and neither can Flammenwerfer Plugin. Games that encounter this issue are all marked as read-only in versions other than 1.0.7, so the 1.0.6 family will not encounter this issue.

## Symptoms

The issue exists in both FsLocalizationPlugin and Flammenwerfer Plugin. Applying a mod that edits localized strings crashes, and the log contains an error:

```
System.IO.InvalidDataException: Not valid REFL chunk.
   at FrostySdk.IO.EbxReaderRiff..ctor(Stream InStream, FileSystemManager fs, Boolean inPatched)
```

## Try
- Check if your fork has an update. They might have already noticed this and picked up the forgotten key!
- Contact your fork's maintainer to fix it, make sure to include a link to this page: `https://github.com/shoushou1106/FlammenwerferPlugin_FrostyV1/wiki/Known-Issues#ERR001`

## Fix

The bug exists in the vanilla codebase, so every fork inherits it. In [`FrostyModManager/Windows/MainWindow.xaml.cs`](https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostyModManager/Windows/MainWindow.xaml.cs) -> [`launchButton_Click()`](https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostyModManager/Windows/MainWindow.xaml.cs#L606):

```diff
// https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.6.4/FrostyModManager/Windows/MainWindow.xaml.cs
// https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostyModManager/Windows/MainWindow.xaml.cs
// FrostyModManager/Windows/MainWindow.xaml.cs
// Applies to 1.0.6 ~ 1.0.7

 public partial class MainWindow : FrostyWindow
 {
     // L283, your version may have done this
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

That's it. This fix is safe for all profiles. It is highly recommended to read on and understand the root cause rather than just copying and leave.

## Deep Dive

This bug has existed since the first version of Frosty Mod Manager, and became a larger issue during the evolution from 1.0.5.9 to 1.0.6. To continue tracing, earlier versions are inspected here.

### 1. All the way back

#### [1.0.3alpha4](https://github.com/GalaxyEham/FrostyToolSuite/releases/tag/v1.0.3alpha) (Earliest I could find)

From this version, the Editor already uses a unified `App.FileSystem`, loaded in `SplashWindow`. This version does not have `PrelaunchWindow`.

```csharp
// Decompiled FrostyEditor.Windows.SplashWindow

public class SplashWindow : Window, IComponentConnector
{
    private async void Window_Loaded(...)
    {
        ...
        // Use OpenFileDialog to ask for game
        ...
        byte[] key = (byte[]) null;
        // Ask or Read Key
        // KeyManager does not exists in this version
        ...
        await this.LoadData(..., key);
        ...
    }

    private async Task<int> LoadData(..., byte[] key)
    {
        ...
        App.FileSystem = new FileSystem(Config.Get<string>("Init", "GamePath", ""));
        foreach (FileSystemSource source in ProfilesLibrary.Sources)
            App.FileSystem.AddSource(source.Path, source.SubDirs);
        App.FileSystem.Initialize(key); // Initialize UNIFIED fs with correct key
        ...
    }
}

// Decompiled FrostyEditor.MainWindow

public class MainWindow : FrostyWindow, IComponentConnector
{
    private async void launchButton_Click(object sender, RoutedEventArgs e)
    {
        ...
        this.ExportMod(...);
        ...
        await new FrostyModExecutor().Run(App.FileSystem, ...);
        ...
    }
}
```

When Launch button clicked, Editor will export current project into a mod, and apply the mod with `App.FileSystem`. This perfect logic is still in 1.0.6.3 and 1.0.7 Editor today.

But Mod Manager goes another way. It does not have `SplashWindow` and `PrelaunchWindow`, directly open `MainWindow`.

```csharp
// Decompiled FrostyModManager.MainWindow

public class MainWindow : FrostyWindow, IComponentConnector, IStyleConnector
{
    private void FrostyWindow_FrostyLoaded(object sender, EventArgs e)
    {
        // Use OpenFileDialog to ask for game
        ...
    }

    private async void launchButton_Click(object sender, RoutedEventArgs e)
    {
        ...
        FileSystem inFs = new FileSystem(Config.Get<string>("Application", "GamePath"));
        foreach (FileSystemSource source in ProfilesLibrary.Sources)
            inFs.AddSource(source.Path, source.SubDirs);
        inFs.Initialize(); // Initialize TEMP fs without key
        ....
        await new FrostyModExecutor().Run(inFs, ...);
        ...
    }
}
```

As the code above, the Mod Manager only creates a temporary `FileSystem` every time user click Launch button. Which made sense at the time. However, it doesn't using a key starting from that point forward.

#### [1.0.4.4](https://github.com/GalaxyEham/FrostyToolSuite/releases/tag/v1.0.4.4)

This version is completely obfuscated and unreadable. But from the changelog, the `KeyManager` is likely added in this version to support FIFA 19.

#### [1.0.4.5](https://github.com/GalaxyEham/FrostyToolSuite/releases/tag/v1.0.4.5)

This version is obfuscated but readable. Confirmed that `KeyManager` exists in this version.

#### [1.0.5](https://github.com/GalaxyEham/FrostyToolSuite/releases/tag/v1.0.5)

This version is obfuscated but readable. It introduce the `PrelaunchWindow` for Editor, and `AddProfileWindow` for Mod Manager.

#### [1.0.5.9](https://github.com/GalaxyEham/FrostyToolSuite/releases/tag/v1.0.5.9)

This is finally a readable version.

```csharp
// Decompiled FrostyEditor.Windows.SplashWindow

public class SplashWindow : Window, IComponentConnector
{
    private async void Window_Loaded(object sender, RoutedEventArgs e)
    {
        ...
        // Introduce KeyManager to support multiple key
        KeyManager.Instance.AddKey("Key1", key);
        if (...)
        {
            // Only used for a few game, keys here not needed by FileSystem
            ...
            KeyManager.Instance.AddKey("Key2", key); 
            ...
            KeyManager.Instance.AddKey("Key3", key);
        }
        ...
        await this.LoadData(..., KeyManager.Instance.GetKey("Key1"), ...);
        ...
    }
}
```

This is what `KeyManager` looks like at that point. Editor still use a unified `FileSystem` with correct Key1.

```csharp
// Decompiled FrostyModManager.MainWindow

public class MainWindow : FrostyWindow, IComponentConnector, IStyleConnector
{
    // Added a PRIVATE FileSystem to verify mods
    private FileSystem fs;

    private void FrostyWindow_FrostyLoaded(...)
    {
        ...
        this.fs = new FileSystem(Config.Get<string>("Init", "GamePath", ""));
        foreach (FileSystemSource source in ProfilesLibrary.Sources)
            this.fs.AddSource(source.Path, source.SubDirs);
        this.fs.Initialize(); // Initialize PRIVATE fs, without key
        ...
    }
    
    private async void launchButton_Click(...)
    {
        FileSystem inFs = new FileSystem(Config.Get<string>("Init", "GamePath", ""));
        foreach (FileSystemSource source in ProfilesLibrary.Sources)
            inFs.AddSource(source.Path, source.SubDirs);
        inFs.Initialize(); // Initialize TEMP fs, still without key
        ...
        await new FrostyModExecutor().Run(inFs, ...);
    }
}
```

As the code above, the Mod Manager keeps the "temporary `FileSystem` every time user click Launch button" structure. But also add a private `FileSystem` to verify mods. While there is a better option to use App.FileSystem uniformly, ... it just works.

#### [c9da4d2](https://github.com/CadeEvs/FrostyToolsuite/tree/c9da4d26ae741a3a02ac7732ccd75f308b256ded) (1.0.6 Alpha 4.5)

This is the first commit where Frosty first being open sourced. It is the work in progress of 1.0.6 (Alpha 5). And here is where the curse began.

It introduces the new, unified `PrelaunchWindow2` for both Editor and Mod Manager, which also brings `SplashWindow` into Mod Manager, and it looked good. But it actually broke the Mod Manager's `FileSystem` structure, yet no one noticed.

```csharp
// https://github.com/CadeEvs/FrostyToolsuite/blob/c9da4d26ae741a3a02ac7732ccd75f308b256ded/FrostyModManager/Windows/SplashWindow.xaml.cs
// FrostyModManager/Windows/SplashWindow.xaml.cs

public partial class SplashWindow : Window
{
    private async void Window_Loaded(object sender, RoutedEventArgs e)
    {
        // This is copied from Editor, so it inherit the same correct logic we found in 1.0.5.9 Editor
        KeyManager.Instance.AddKey("Key1", key);
        if (...)
        {
            ...
            KeyManager.Instance.AddKey("Key2", key);
            ...
            KeyManager.Instance.AddKey("Key3", key);
        }

        string basePath = Config.Get<string>("GamePath", "", ConfigScope.Game); // Now use "GamePath"
        Frosty.Core.App.FileSystem = new FileSystem(basePath);
        foreach (FileSystemSource source in ProfilesLibrary.Sources)
            Frosty.Core.App.FileSystem.AddSource(source.Path, source.SubDirs);
        Frosty.Core.App.FileSystem.Initialize(KeyManager.Instance.GetKey("Key1")); // Initialize UNIFIED fs with correct key
    }
}
```

Looks perfect right? It feels one step away. But please look:

```csharp
// https://github.com/CadeEvs/FrostyToolsuite/blob/c9da4d26ae741a3a02ac7732ccd75f308b256ded/FrostyModManager/Windows/MainWindow.xaml.cs
// FrostyModManager/Windows/MainWindow.xaml.cs

public partial class MainWindow : FrostyWindow
{
    // KEEPS the PRIVATE fs and still used to verify mods, AND process mod actions
    private FileSystem fs;

    private void FrostyWindow_FrostyLoaded(object sender, EventArgs e)
    {
        ...
        string gamePath = Config.Get<string>("GamePath", "", ConfigScope.Game);
        ...
        fs = new FileSystem(gamePath);
        foreach (FileSystemSource source in ProfilesLibrary.Sources)
            fs.AddSource(source.Path, source.SubDirs);
        fs.Initialize(); // Initialize PRIVATE fs, without key
    }

    private void launchButton_Click(object sender, RoutedEventArgs e)
    {
        ...
        // No longer have the temp inFs
        Frosty.Core.App.FileSystem = new FileSystem(Config.Get<string>("GamePath", "", ConfigScope.Game));
        foreach (FileSystemSource source in ProfilesLibrary.Sources)
            Frosty.Core.App.FileSystem.AddSource(source.Path, source.SubDirs);
        Frosty.Core.App.FileSystem.Initialize(); // OVERWRITE the UNIFIED fs, without key
        ...
        modExecutor.Run(fs, ...); // Use the PRIVATE fs to apply mods.
        ...
    }
}
```

I can't believe people wrote this without AI. WHAT THE FFFF???

- The UNIFIED `App.FileSystem` is initialized correctly by SplashWindow.

- Mod Manager still have it's PRIVATE `fs`, and used for verify mods and mod actions.

- In Mod Manager, no code actually uses UNIFIED `App.FileSystem`.

- When Launch button clicked:

   - The UNIFIED `App.FileSystem` get overwritten, without key.

   - Use PRIVATE `fs` to apply mods.

\**dizzy & slumping back into my chair, feeling like just watched an atomic bomb go off*\*

This bug was never fixed in the 1.0.6.x family. All versions inherit it. Except...

#### [1.0.7](https://github.com/CadeEvs/FrostyToolsuite/tree/1.0.7)

In official 1.0.7 branch, it was fixed, but not completely. See [401f747](https://github.com/CadeEvs/FrostyToolsuite/commit/401f747ae6eb3e409206fb86a957fdc5c82f2ac4#diff-1bdfd297bfa278eb390fe898f217772be11541696c30289820267a875fe8be52L283)

```csharp
// https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostyModManager/Windows/MainWindow.xaml.cs
// FrostyModManager/Windows/MainWindow.xaml.cs

public partial class MainWindow : FrostyWindow
{
    // Note: FileSystem is renamed into FileSystemManager in 1.0.7
    // The PRIVATE fs is bound to UNIFIED App.FileSystemManager, so the name `fs` only acts as a nickname
    private FileSystemManager fs => Frosty.Core.App.FileSystemManager;

    private void FrostyWindow_FrostyLoaded(object sender, EventArgs e)
    {
        ...
        // The initialize PRIVATE fs part has been REMOVED
        ...
    }

    private void launchButton_Click(object sender, RoutedEventArgs e)
    {
        ...
        // This part is forgotten
        Frosty.Core.App.FileSystem = new FileSystem(Config.Get<string>("GamePath", "", ConfigScope.Game));
        foreach (FileSystemSource source in ProfilesLibrary.Sources)
            Frosty.Core.App.FileSystem.AddSource(source.Path, source.SubDirs);
        Frosty.Core.App.FileSystem.Initialize(); // OVERWRITE the UNIFIED fs, without key
        ...
        modExecutor.Run(fs, ...); // Use the UNIFIED fs to apply mods, since `fs` act as a nickname now.
        ...
    }
}
```

As the code above, it almost fixed, but not.

- The UNIFIED `App.FileSystem` is initialized correctly by SplashWindow.

- The PRIVATE `fs` is bound to => UNIFIED `App.FileSystem`

- In Mod Manager, all code now uses `fs` => UNIFIED `App.FileSystem`.

- When Launch button clicked:

   - The UNIFIED `App.FileSystem` get overwritten, without key.

   - Use `fs` => UNIFIED `App.FileSystem` to apply mods.

#### Review

That's the whole trip. If you are confused, check this:

| In What | Editor (Others are Mod Manager) | 1.0.3alpha4 | 1.0.5.9 | 1.0.6 (Alpha 5) - 1.0.6.3 | 1.0.7 |
|---|---|---|---|---|---|
| During `SplashWindow` | Initialize UNIFIED fs (With Key) | No `SplashWindow` | No `SplashWindow` | Initialize UNIFIED fs (With Key) | Initialize UNIFIED fs (With Key) |
| On `MainWindow` Loaded | Do nothing | Do nothing | Initialize PRIVATE fs (With**out** Key) | Initialize PRIVATE fs (With**out** Key) | Bound PRIVATE fs to UNIFIED fs |
| Launch Button Clicked | Use UNIFIED fs to apply mods | Create TEMP fs to apply mods (With**out** Key) | Create TEMP fs to apply mods (With**out** Key) | Overwrite UNIFIED fs (With**out** Key) + Use PRIVATE fs to apply mods | Overwrite UNIFIED fs (With**out** Key), and apply mods with it |

### 2. What did it caused?

#### 1. The Base - How Frosty read EBX

Newer Frostbite games (use `EbxReaderV2` and `EbxReaderRiff`) do not store type information inside each EBX file. They keep one shared table `SharedTypeDescriptors.ebx`, and the EBX files reference it. Frosty loads that table from [`FileSystemManager.memoryFs`](https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostySdk/Managers/FileSystemManager.cs#L106) built during startup by calling `FileSystemManager.Initialize()`.

| `EbxVersion` | Reader | Use shared table |
|---|---|---|
| Even number, except 6 | `EbxReader` | No |
| Odd number | `EbxReaderV2` | Yes |
| 6 | `EbxReaderRiff` | Yes |
> Visualized from 1.0.7 [CreateReader()](https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostySdk/IO/EbxReader.cs#L567-L570)

#### 2. The Key - How Frosty decrypt EBX

The memoryFs comes from the game's `initfs`. [`FileSystemManager`](https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostySdk/Managers/FileSystemManager.cs) populates it in [`Initialize()`](https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostySdk/Managers/FileSystemManager.cs#L120) -> [`LoadInitfs()`](https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostySdk/Managers/FileSystemManager.cs#L284)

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
        
        // For games that require a key e.g. NFS Heat, FIFA, Anthem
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

        // For games that do not require a key e.g. DAI, SWBF2, PvZGW2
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

For unencrypted games, `LoadInitfs()` load `initfs` into `memoryFs` whatever the key is. So unencrypted games can and will indeed pass a null key in.

But encrypted games must pass a vaild key, otherwise `LoadInitfs()` cannot load anything and and returns with an empty `memoryFs`, then `SharedTypeDescriptors.ebx` is unavailable to every reader that asks for it.

#### 3. The Survivor - Why only Flammenwerfer and FsLocalization Loader are the unlucky ones?

Across the whole Frosty repo, only three custom action handlers read an EBX asset while applying mods, and two of them ship inside `TestPlugin` which is a example template. The only one left is FsLocalization Loader. Every other handler only works with RES or CHUNK data, which does not call EBX reader or writer.

#### 4. The Exception - Why only 1.0.7 affected

This issue has existed since the first commit, which was when Frosty became open source. Frosty 1.0.6 family contains the same bug and the same shared table logic. But it avoids this by simply setting all `EbxReaderV2` games to read-only. `EbxReader` games survive because it never reads shared table. Let's pull back the table:

| `EbxVersion` | Reader | Use shared table |
|---|---|---|
| Even, except 6 | `EbxReader` | No |
| Odd | `EbxReaderV2` | Yes |
| 6 | `EbxReaderRiff` | Yes |
> Visualized from 1.0.7 [CreateReader()](https://github.com/CadeEvs/FrostyToolsuite/blob/1.0.7/FrostySdk/IO/EbxReader.cs#L567-L570)

And more real data:

| Game | Read-Only | Requires Key | Use FsLoc Format | `EbxVersion` | Reader | Added in |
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

In 1.0.6 family, the only exception is FIFA 20, which doesn't use the FsLoc format, so the issue never happens.

`EbxReaderRiff` is introduced in 1.0.7, only 1.0.7 and its forks attempts to mod other games using `EbxReaderV2` and `EbxReaderRiff`, and expose the bug.
