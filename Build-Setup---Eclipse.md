### Eclipse/Ubuntu setup
First open a terminal window and run the following commands:
```
# Install dev tools
sudo apt-get install eclipse git-gui gitk
sudo apt-get update
 
# Download Droidplanner project
mkdir projects
cd projects/
git clone https://github.com/DroidPlanner/droidplanner.git
cd
```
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