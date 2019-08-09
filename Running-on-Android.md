
<br>

### Requirements

- GTA:SA installed on your PC

- Android 4.1 or higher

- CPU: Snapdragon 820 or better

- 1 GB RAM

- at least 1.5 GB storage space

- minimum 800x480 resolution


<br>

### Instructions

- [Download APK](https://github.com/GTA-ASM/SanAndreasUnity/releases/download/v3.1/SanAndreasUnity.apk)

- Install APK - If the installation is blocked by Play Protect (it can happen on newer phones), then you will need to disable it before installing. This happens because Google blocks all applications that are not downloaded from Play Store. To disable Play Protect: open Play Store, click top left button, click Play Protect, click settings button (top right), uncheck options.

- Copy GTA from PC to your phone - it takes around 5 GB, but if you don't have enough space, you can skip copying `audio` folder (which will save you 3.5 GB)

- Start the game


<br>

### Tips

- If your frame rate drops when close to a vehicle, then you can increase camera distance: Options => Camera => Camera distance from ped & Camera distance from vehicle. Set them to 15.

- In case of low FPS in Main scene, try to decrease camera far clip plane (Options => Camera) and max draw distance (Options => World). Set them to 150.


<br>

### Notes

Currently, the game is very demanding on Android. In the middle of Las Venturas, it runs at 10 FPS on an average phone. Even when draw distance and far clip plane are reduced, the FPS isn't much better. The cause of this is unknown, but it's probably related to unsupported texture format, or shaders. More profiling needs to be done. On the other hand, it runs at 30 FPS in Demo scene.

Another strange thing is a huge FPS drop when camera is close to a vehicle.


<br>
