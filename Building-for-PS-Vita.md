

## Requirements

- Official Vita SDK installed
- Unity installed (2018.2 is recommended)
- Unity Playstation Vita Support for Editor installed (needs to match the version of your Unity Editor)
- UnityTools from SilicaAndPina https://bitbucket.org/SilicaAndPina/unitytools/downloads/UnityTools.exe

## Steps

- Open Startup.scene in Unity
- Go to "File - Build Settings - PS Vita" and do "Switch Platform" (it will recompile scripts)
- Change "Build Type" to "PSVita Package"
- Now you can "Build" it (it takes a long while)
- Once it's finished, extract the ZIP file and enter the "Files" directory inside the extracted folder.
Get it's folder path, we'll need it.
- We'll use UnityTools with this command:
`UnityTools.exe -i <FILES_FOLDER_DIRECTORY> -o <OUTPUT_VPK_NAME> -f -u -p`
<br><FILES_FOLDER_DIRECTORY> being the folder path you copied and <OUTPUT_VPK_NAME> being the name you want the VPK to be.
This will give a VPK.
- Open it in 7-zip as a ZIP file.
Enter the "Media" folder.
From the "SanAndreasUnity" project folder, copy the "Data" folder and "config.json" to the "Media" folder.
Create a new file called "config.user.json", "json" being the extension and fill it with this:
```
{
  "game_dir": "/app0/Media/sa"
}
```
- Transfer the VPK to Vita using VitaShell's USB mode.
- Install the VPK.
- Connect the Vita to PC using VitaShell's USB mode. Rename the GTA:SA folder to "sa" and copy it to "ux0:/app/UNSA19844/Media".
<br>Note that this step needs to be done only once. Also, you can skip copying "audio" folder, which will save you 3.5 GB of space.
