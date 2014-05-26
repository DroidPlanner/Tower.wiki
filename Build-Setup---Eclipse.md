## Eclipse Environment setup
First open a terminal window and run the following commands:
```
# Install dev tools
sudo apt-get install eclipse git-gui gitk
sudo apt-get update
```

#### Andoroid SDK setup
Open Eclipse, and go to the menu "Help>Install new software...". At the work with boxt type ```https://dl-ssl.google.com/android/eclipse/```, and select the "Developer Tools" checkbox. Advance though the next screens installing the Android SDK.
![](http://s16.postimg.org/epelpunud/Screenshot_from_2014_05_26_11_54_17.png)

Eclipse should restart with a warning message saying that you haven't setup the SDK, ignore that by clinking close. You should now have the "Welcome to Android Development" screen on which you should be able to just click next to download the required SDK files.
![](http://s8.postimg.org/o0ofpo1rp/Screenshot_from_2014_05_26_11_58_36.png)

Now you have the SDK installed, but it will complain that you need to install the build tools component. Just hit "Open SDK Manager" so we can install the missing component and others required by DroidPlanner. Make sure the following selections are made:
* Android Support Repository
* Android Support Library
* Google Play Services
* Google Repository

![](http://s4.postimg.org/77y9ya0il/Screenshot_from_2014_05_26_12_05_17.png)

## Building the app
If you haven't cloned (got a copy of) the project, go do it now: [Cloning the project](https://github.com/DroidPlanner/droidplanner/wiki/Build-Setup---GIT)

With the source in your computer, import the project into eclipse by going to File>Import>Android> Existing Android Code into Workspace.
![](https://github.com/DroidPlanner/droidplanner/wiki/Images/setupEclipse2.png)

Now on the next screen browse to the root directory of the project, when selected the screen should look like the image bellow:
![](http://s14.postimg.org/xintn52dt/Screenshot_from_2014_05_26_12_23_56.png)

When hitting finish wait until eclipse finishes building the project automatically, and it should show up without errors.

## Running the App
Now let's just run the app on your device:
![](https://github.com/DroidPlanner/droidplanner/wiki/Images/setupEclipse4.png)
![](https://github.com/DroidPlanner/droidplanner/wiki/Images/setupEclipse5.png)

If you have a android device connected to your PC via usb cable (or through adb over wifi) it should show up in the next screen. If so just select it and hit ok.
![](https://github.com/DroidPlanner/droidplanner/wiki/Images/setupEclipse6.png)
