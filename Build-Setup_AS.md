## Android Studio environment setup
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
