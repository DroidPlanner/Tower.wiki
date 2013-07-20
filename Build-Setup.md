This is a quick guide of how to setup your environment to build an deploy DroidPlanner to your Device using the source code.

Download Git: [Git download](http://git-scm.com/downloads). And install it.

Now open Git GUI. Select Git clone, and type the following address: [https://github.com/arthurbenemann/droidplanner.git](https://github.com/arthurbenemann/droidplanner.git)
On the target directory type a folder on your PC (type in a new folder, that the git will generate).
[[/Images/setupGit1.png]]

Goto the [Android SDK website](http://developer.android.com/sdk/index.html)
 and download the ADT bundle.
[[/Images/setupEclipse7.png]]

Extract the files in he ZIP files to a folder in your PC. Open the Eclipse program in "./eclipse/eclipse.exe"
[[/Images/setupEclipse8.png]]

Import the DroidPlanner project into Eclipse.
[[/Images/setupEclipse1.png]]
[[/Images/setupEclipse2.png]]
[[/Images/setupEclipse3.png]]

After importing the project and both library's (mavlink and googlemaps), run the project.
[[/Images/setupEclipse4.png]]
[[/Images/setupEclipse5.png]]

If you have a android device connected to your PC via usb cable (or through adb over wifi) it should show up in the next screen. If so  just select it and hit ok.

[[/Images/setupEclipse6.png]]

###Making Google Maps work

To enable Google Maps after compiling you'll need to generate a new key and replace that key in the manifest. Please follow [Installing The Google Maps Android V2 API](https://developers.google.com/maps/documentation/android/start#installing_the_google_maps_android_v2_api)