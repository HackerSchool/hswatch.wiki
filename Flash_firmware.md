# How to Flash HSWatch Firmware

## Development toolchain install

### These steps should be followed for both Windows and Linux users:
1. Download and install Visual Studio Code: [https://code.visualstudio.com/](https://code.visualstudio.com/);
2. Open Visual Studio Code and click in extensions tab on the navigation bar on the left side of the screen;
3. Search for PlatformIO IDE extension;
4. Install PlatformIO IDE;

![PlatformIO installation](https://github.com/HackerSchool/hswatch/blob/master/docs/img/platformio-install.png)

### Step for Linux users only:
- If you use Ubuntu\Debian you may need to add own “username” to the “dialout” group if they are not “root”, doing this issuing:

`sudo usermod -a -G dialout $USER`

`sudo usermod -a -G plugdev $USER`

- Similarly, Arch users may need to add their user to the “uucp” group:

`sudo usermod -a -G uucp $USER`

`sudo usermod -a -G lock $USER`

Note: You will need to log out and log back in again (or reboot) for the user group changes to take effect.

Also for Arch users: the `brltty` package interferes with the USB connection, so you have to [uncomment a few lines on a udev rule](https://bbs.archlinux.org/viewtopic.php?id=270617) or uninstall the package.

## Build and Upload firmware

1. Clone or Download the HSWatch repository: [https://github.com/HackerSchool/hswatch](https://github.com/HackerSchool/hswatch); 
2. Open Visual Studio Code and go to *File>Open Folder...* and select the *hswatch* subfolder inside the downloaded repository. **It is important to open the subfolder and not the root of the repository, so that Visual Studio Code recognizes the platfromIO project**;
3. Connect the HSWatch to the computer via the USB cable and press upload button (arrow shaped button) in the bottom bar of Visual Studio Code. **If some Visual Studio Code error shows up, try to open the *platformio.ini* file and upload again, just to make sure it recognizes the folder as a platformIO project**;
4. Wait until the end of the building and upload process and watch if HSWatch restarts by showing the HS logo.

![Upload](https://github.com/HackerSchool/hswatch/blob/master/docs/img/upload.png)

## Test HSWatch peripherals

1. Go to *Chronograph & Timer* app on the HSWatch main menu and set the timer to count down 3 seconds and start the timer. After counting down 3 seconds you should hear the watch buzzer and fell the vibration motor working;
2. Go to *Flashlight* app on the HSWatch main menu and turn the Led On. To test all the colors change the color of the led in the *Flashlight* app.

To help navigate in the HSWatch menus to the previous tasks, follow the user manual images in the following directory: [https://github.com/HackerSchool/hswatch/tree/master/docs/img/user_manual](https://github.com/HackerSchool/hswatch/tree/master/docs/img/user_manual).