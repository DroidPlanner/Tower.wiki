DroidPlanner connects to the APM board on the drone via Wifi or USB.  Let's do a quick explanation of how to do that

# USB
To connect via USB you will need a USB On-the-Go cable and a 3DR telemetry module like the on in the following picture.
* 3DR Radio USB "Ground" module

![3dr](https://store.diydrones.com/v/vspfiles/photos/BR-3DRUSB915-2T.jpg)

USB OTG cable

![usb](https://encrypted-tbn2.gstatic.com/images?q=tbn:ANd9GcToUFZeXaJ6CXGqcQsZ1IT8u8HSBIQ6LgMZKcR-hcKzfIqt0n4Vew)


 Connect a 3DR module to the Android device via this cable and droiplanner should pop up. From there you just need to hit "Connect". 
![](http://api.ning.com/files/D7OtuoxqP975TUE3WXJ8hDVCaED6tltfRmxI5bnnXwPbbHGzNEvLyuG0xUYaSX0tHdusE3vlc-dOdkeLCnxy2Lx73dM6NVOQ/IMG_20130407_184406.jpg?width=750)

(Thanks for user afernan for this picture)
Here is a video explaining it:
[http://vimeo.com/63518230](http://vimeo.com/63518230)

# TCP
There are multiple ways to connect via a TCP connection, let's go trough some of them:

* EthernetGCS board - This is probably the best option since it has a 3DR RF module already on board, just plug and play.

[[/Images/EthernetGCS.png]]

* (fast way to test the app) Use some software to redirect a serial port from your pc to a TCP port, you need to have a 3DR RF module connected to the PC. I use [Pira CZ Remote COM](http://www.pira.cz/eng/piracom.htm) with the following settings (replace the COM port to the port your RF module is connected):

![piracom](http://api.ning.com:80/files/4iqR7n6daXX4GnsMh0akoZFLVY5wZGG3bXQAfBVsfYZL9Q0S73AnXbXKGRhlICJBrroTq5xVqs7QOUqSJnVkKfURjFvDWB-u/Untitled.png)

* Chinese Serial-to-TCP bridge from [ebay](http://www.ebay.com/itm/Serial-Device-Server-RS232-RS485-to-Ethernet-TCP-IP-UDP-/271110224050?pt=LH_DefaultDomain_0&hash=item3f1f6db8b2) ($20).

![ethernetmodule](http://thumbs4.ebaystatic.com/d/l225/m/m6JlWqwb4FzxPJKdp-yP-6Q.jpg)
* Chine Serial-to-Wifi module from [ebay](http://www.ebay.com/itm/RS232-TTL-serial-to-ethernet-converter-tcp-ip-module-small-size-/230898794139?pt=LH_DefaultDomain_0&hash=item35c2a3fe9b)

![wifimodule](http://thumbs3.ebaystatic.com/d/l225/m/mVDDHHw1LsrYqx_VqVdYbew.jpg)
* A Raspberry PI board with a TCP to serial redirection software

![raps](http://www.raspberrypi.org/wp-content/uploads/2011/07/7513051848_9a6ef2feb8_o.jpeg)
* A modified WRT54GS router. With custom firmware to create a bridge to one of the internal serial ports.Take a look at [this link](http://www.andrewhazelden.com/blog/2010/01/how-to-use-the-serial-ports-on-a-linksys-wrt54gs-with-dd-wrt-v24/) to see how to do that.

![router](http://salestores.com/stores/images/images_747/WRT54G.jpg?width=250)


Some of the above options just give a serial to TCP bridge, you still need to add a 3DR RF radio to communicate with the drone. And most have a Ethernet port on the TCP side so you will need a WiFi router to be able to connect wireless via the Android Device.

Here is a picture of the complete base station system (using the EthernetGCS board):

[[/Images/EthernetGCSHoleScene.png]]