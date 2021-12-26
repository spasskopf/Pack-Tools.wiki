Sometimes there are invalid pack.mcmeta files in a resource pack preventing it from showing in the pack menu.
If you are using [aycy's resource pack manager mod v1.2](https://www.youtube.com/watch?v=OQZFWrrEcYM) this can go as far as not loading any subdirectories because of one invalid file.

This tool scans your resource pack directory and reports any broken files.

Consider this example log message:
```text
[STDERR]: [java.lang.ThreadGroup:uncaughtException:-1]: com.google.gson.JsonParseException:
com.google.gson.JsonSyntaxException: com.google.gson.stream.MalformedJsonException: Invalid escape sequence at line 4 column 30 path $.pack.description
...
at me.aycy.resourcepackmanager.utils.PackUtils.createEntry(PackUtils.java:56)
```
Somewhere there is an invalid escape (in this example `\!`), however we don't know in which file exactly. That is exactly what this tool is for:

After downloading a packfolder this toll found 7 invalid files:
```text
 ==== SUMMARY ====
 7 invalid files
 1.8 AciDicBliTzz Short Sword Pack By TBNRnorton.zip invalid pack.mcmeta
 Default low fire.zip invalid pack.mcmeta
 Zick7Zack - b500k Pack.zip no pack.mcmeta
 §bDefault §8[§7Revamp§8].zip no pack.mcmeta
 §r§lFurfSky §6§lReborn §8§lFL §8§l[§71.3.2§8§l.zip invalid pack.mcmeta
 §r§lFurfSky §6§lReborn §8§lOV §8§l[§71.3.2§8§l].zip invalid pack.mcmeta
 §r§lFurfSky §6§lReborn §8§lOV+ §8§l[§71.3.2§8§l].zip invalid pack.mcmeta
 =================
```
5 files contain invalid pack.mcmeta files, 2 files don't even have pack.mcmeta files

## Fixing the problems
### Invalid pack.mcmeta
Invalid pack.mcmeta files can be fixed with easily, just by using a normal text editor.
1. Locate the corrupted resource pack   
   In the output summary copy the resource pack's path and navigate to the parent directory using a file explorer.
2. Locate the problem   
    Search for the pack's name in the program's output before the summary section to find the actual problem   
    Example:
```text
File §r§lFurfSky §6§lReborn §8§lOV §8§l[§71.3.2§8§l].zip contains invalid pack.mcmeta!
Invalid control character at: line 4 column 48 (char 86)
```
This means that there is an invalid character in the fourth line.
Now either unzip the file, or view its contents with a program like 7zip (or winrar _if you have a license key_)
![img.png](https://github.com/spasskopf/Pack-Tools/blob/master/img/pack_view.png)
As you can see the String in line 4 contains a line break, which is invalid.
Remove the line break, save the file and zip it again if you unzipped it.
This should fix the problem.

Fixed pack.mcmeta:
```json
{
  "pack": {
    "pack_format": 1,
    "description": "MC Versions 1.8.9 - 1.12.2 \u00A7r\u00A77Pack Version: 1.3.2"
  }
}

```
### Missing pack.mcmeta
This issue is often caused by having a directory containing the actual resource pack inside the zip file.

Look at this zip file:
```bash
$ unzip -l Overlay.zip
Archive:  Overlay.zip
  Length  Name
--------- ----
        0 Overlay/
        0 Overlay/assets/
        0 Overlay/assets/minecraft/
        0 Overlay/assets/minecraft/textures/
```
As you can see the file contains a folder containing the actual resource pack.
#### Fix
1. Unzip the file into a directory (in this example `packdir`)
   ```
    packdir
        <Some Folder that contains the resource pack>
            pack.mcmeta
            pack.png
            assets
                ...
   ```
2. Move the content's of the folder into your directory (`mv <Foldername>/* .`)
3. Delete the **empty** folder (`rm -r foldername`)
4. Zip the remaining files / the actual resource pack (`zip *`)
5. Move the zip file to your resource pack folder

Example output of the created zip file:
Note: this example pack does not contain a `pack.png` file
Comments start with `#`
```shell
$ unzip Overlay.zip
Archive:  Overlay.zip
   creating: Overlay/
   creating: Overlay/assets/
   creating: Overlay/assets/minecraft/
...
$ ls
Overlay  Overlay.zip 
$ cd Overlay
Overlay $ ls
assets  pack.mcmeta
#The overlay folder contains the actual resource pack
Overlay $ cd ..
$ mv Overlay/* .
#Move everything to the working directory
$ ls
Overlay  Overlay.zip  assets  pack.mcmeta
$ cd overlay
Overlay $ ls
#Overlay folder is now empty
Overlay $ cd ..
$ rm -r overlay
#Delete empty directory
$ ls
Overlay.zip  assets  pack.mcmeta
$ rm Overlay.zip
#Delete old resource pack if exists
#Now zip the contents of this folder and your pack is ready
```