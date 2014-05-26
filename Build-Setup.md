This is a quick guide of how to setup your environment to build an deploy DroidPlanner to your device using the source code.

You may want to fork the Droidplanner project into your own github account. This will allow you to make changes and commit back to your local fork while developing and testing. Once your changes are complete, you can then submit a pull request to the main project.

Development is done on the master branch, and releases are tagged from master. Substantial features are developed in branches and merged into master once complete and tested.

### Windows
Download Git: [Git download](http://git-scm.com/downloads). And install it.

Now open Git GUI. Select Git clone, and type the following address: [https://github.com/DroidPlanner/droidplanner.git](https://github.com/DroidPlanner/droidplanner.git)
On the target directory type a folder on your PC (type in a new folder, that the git will generate).
[[/Images/setupGit1.png]]

### Mac/Linux
Fork the droidplanner project:

Then, in your terminal app:
```
$ git clone git@github.com:<YOUR_GITHUB_USERNAME>/droidplanner.git droidplanner
$ cd droidplanner
# Initialize and update submodule projects.
$ git submodule init;git submodule update
```
Occasionally you'll want to update your local fork with the upstream changes. To do this you'll need to add the main repository as a remote, then fetch and merge the changes into your local fork.

```
# From your local droidplanner folder (You only need to do this the first time):
$ git remote add upstream https://github.com/DroidPlanner/droidplanner.git
```
Then, each time you want to update your fork:
```
$ git fetch upstream
$ git merge upstream/master
```

If you want to learn more about Github workflow with forks and whatnot, you can read the [Github docs](https://help.github.com/articles/fork-a-repo).

## Development environment setup
Droidplanner is configured to use Android Studio, so you'll need to [download Android Studio](http://developer.android.com/sdk/installing/studio.html).

Once Android Studio is installed and running, choose Import Project and navigate to your local ```droidplanner``` folder. Choose the ```build.gradle``` file and Android Studio should import and open the project.

### Configure Android Studio
Droidplanner requires Google Play Services for displaying and using Google Maps.

In Android Studio, choose Tools > Android > SDK Manager

In the SDK Manager window, make sure the following selections are made:
- Android Support Repository
- Android Support Library
- Google Play Services
- Google Repository

![](http://f.cl.ly/items/3J1M1F082a1I211N1A10/Screen%20Shot%202014-03-09%20at%201.08.44%20PM.png)

## Building the app
You should now be ready to build and run the app on your test device.

The first time you try to run the application you'll need to set up your Run/Debug Configuration.

Choose Run > Edit Configurations... and click the '+' symbol at the top left of the window. Enter a name for the configuration at the top of the window ('Droidplanner' is fine), then select 'Android Application.' 

Now choose 'Droidplanner' in the Module dropdown and 'USB Device' under the Target Device section. 

![](http://f.cl.ly/items/0E2n3Z1s2s2z1k0w1Q3g/c2p74c0ohhfj.png)

Save these settings, then connect your Android device via USB and choose Run > Debug. At this point the app should install and launch on your device. If you are having trouble, email the [droidplanner dev mailing list](https://groups.google.com/forum/#!forum/droidplanner).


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

###Making Google Maps work
You should now have Droidplanner running on your development phone, but you'll notice that the map tiles aren't loading, and you'll see an error in Android Studio. To see the maps on your development device, you'll need to generate your own Google Maps API key via the Google API console (or Google Cloud console). The package name for Droidplanner is 'org.droidplanner' as listed in the AndroidManifest.xml file.

Please follow [Installing The Google Maps Android V2 API](https://developers.google.com/maps/documentation/android/start#installing_the_google_maps_android_v2_api)

Once you have obtained your API key, open the AndroidManifest.xml file and find the entry for the Google Maps API key:

![Google Maps API key](http://f.cl.ly/items/0v0V3b3n0E303s400x2i/Screen%20Shot%202014-03-09%20at%201.27.53%20PM.png)

You should now see Google Maps tiles when debugging the app.