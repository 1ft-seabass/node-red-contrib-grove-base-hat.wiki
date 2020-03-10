The article about  a installation example as of 2020/3/10.

## Configuration

* Raspberry Pi 3B+
* Raspbian image (Release date: 2020-02-13)
* Raspberry Pi Imager

And this environment around

* Windows 10
* A general SD Card reader/writer
* A general SD Card 16GB

## Installing Raspbian to formatted SD card using Raspberry Pi Imager

![image](https://i.gyazo.com/62d39bd7951f4c0bb015f09b4f5b3cef.png)

[Raspberry Pi Downloads \- Software for the Raspberry Pi](https://www.raspberrypi.org/downloads/)

The Raspberry Pi image installation choosed "Raspberry Pi Imager" this time. This software is released recently. Read the detail usage refered to [here official article](https://www.raspberrypi.org/blog/raspberry-pi-imager-imaging-utility/).

![image](https://i.gyazo.com/37598623f9970d2549cfed0ce36338c5.png)

Launch Raspberry Pi Imager.

![image](https://i.gyazo.com/8a6374b5f3250521e9445d9466803336.png)

Operating system chooses Raspbian Full. It is Released 2020-02-13 as of 2020/3/10.

![image](https://i.gyazo.com/eddfa58dd92b5425028b1880c7bf02c6.png)

Click WRITE Button and wait for a while.

![image](https://i.gyazo.com/b0710d0371ace66300a0cc11e5d0b267.png)

Finished.

## Setting on the first launch

### Setting Raspberry Pi Configration

![image](https://i.gyazo.com/1981524b15623f28656d7e3d6060f931.png)

Launch Raspberry Pi Configration from menu.

![image](https://i.gyazo.com/2912f2fbb92bd5f37bcc74ca7d763be4.png)

* SSH
    * Select to Enable
* VNC
    * Select to Enable

### Setting Welcome to Raspberry Pi flow

Setting some options such as "Set Country" , "Wi-Fi Setting" and "Password".

![image](https://i.gyazo.com/dbcf932c0dcc53b3ada4d3b30f9eb9b2.png)

Complete until "Update Software".

![image](https://i.gyazo.com/dc753c0ba6e5d4f34a92a6b5b8cfc76f.png)

Click Restart button at this window.

## Setting on the second launch

### Installing Grove Base Hat software

http://wiki.seeedstudio.com/Grove_Base_Hat_for_Raspberry_Pi/#installation

### Installing Node-RED

Execute the bash command described in "Installing Node-RED".

https://nodered.org/docs/getting-started/raspberrypi

![image](https://i.gyazo.com/3354381ae0d5ff0fcc1661739dc35dcb.png)

### Shutdown for setting

```
sudo shutdown -h now
```

Shutdown for setting Grove Base Hat as physical.

## Equipping Grove Base Hat

![image](https://i.gyazo.com/dbe2a573efd7b2bbbbc80c4a821241d8.jpg)

Prepare Grove Base Hat.

![image](https://i.gyazo.com/3cf939e95d5a25d0f568e555c9b55ed3.jpg)

Equiped Grove Base Hat in Raspberry Pi 3B+.

![image](https://i.gyazo.com/f34801d9345a366aff342e4db0bc1e05.jpg)

And Connect Grove LED in D5 port.

![image](https://i.gyazo.com/6ce6dd203804034cba19796153ed74b0.jpg)

Launch Raspberry Pi 3B+.

## Check Grove Base Hat libraries.

In first, check to enable working Grove Base Hat libraries.

```
grove_led 5
```

Execute the bash command to python Grove Base Hat library.

![image](https://github.com/1ft-seabass/node-red-contrib-grove-base-hat/blob/master/images/wiki/The-one-of-installation-example-as-of-2020-03-10/movie01.gif)

Grove LED will work like this. the terminal will respond "Hat Name = 'Grove Base Hat RPi'".

Terminate the execution with Ctrl + C.

This check comfirmed that Grove Base Hat libraries are working.

## Installing node-red-contrib-grove-base-hat

![image](https://i.gyazo.com/50cac47e4d53933681312ba52c537847.png)

Launch Node-RED. The current version is v1.0.4.

![image](https://i.gyazo.com/c12b7845e1fa8feb0d61dd7c44ec3b69.png)

Install node-red-contrib-grove-base-hat from the Manage Palette ( via. https://nodered.org/docs/user-guide/runtime/adding-nodes )

![image](https://i.gyazo.com/15af9156b882718b56f43a362f8f9483.png)

Installed this node.

## Import the sample flow

![image](https://i.gyazo.com/2bc89f1d8a80fa26c437a399e9dcc532.png)

Import the sample flow but it already set as D18.

![image](https://i.gyazo.com/d381d0af129feb7864cdf3bf46654b0e.png)

Adjust D5 in the detail node setting. 

![image](https://i.gyazo.com/5a468d573ce3fa43bd0ca23f1b8e57b3.png)

Don't forget deploy.

## Check the flow and Grove LED

[![Image from Gyazo](https://i.gyazo.com/2f96560a5baabf9d34a2a30c8f2a535b.gif)](https://gyazo.com/2f96560a5baabf9d34a2a30c8f2a535b)

Click 1 and 0 inject nodes alternately.

![image](https://github.com/1ft-seabass/node-red-contrib-grove-base-hat/blob/master/images/wiki/The-one-of-installation-example-as-of-2020-03-10/movie03.gif)

Grove LED will work like this. It sync with that click operations.

Done! This check comfirmed that Grove Base Hat libraries and node-red-contrib-grove-base-hat node are working.

## And Also

Another pattern succeeded already.

* Raspberry Pi 4B
* Raspbian image (Release date: 2020-02-13)
* Raspberry Pi Imager
