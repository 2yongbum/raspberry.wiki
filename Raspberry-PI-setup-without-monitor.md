This page is based on   
https://learn.sparkfun.com/tutorials/headless-raspberry-pi-setup/all  
https://medium.com/@swarnakar.ani24/setting-up-headless-raspberry-pi-using-uart-pins-10e775cb5a7a  
https://kevinko.tistory.com/29


![](https://cdn.sparkfun.com/r/600-600/assets/learn_tutorials/7/6/0/Headless_RPi_Tutorial-02.jpg)

## 1. Download latest Raspbian from Raspberry official website.
link: https://www.raspberrypi.org/downloads/

Now , Raspberry Pi foundation offers Raspbian OS in three flavours. If you want to use Raspberry Pi always in headless mode means no monitor , keyboard and mouse then go with Lite version else choose the other.I am using a 32GB SD card from Samsung but any class 10 or above SD card with minimum 8GB size should work.

## 2. Flash Raspbian OS onto SD card .
After downloading the suitable flavour of Raspbian OS , extract the .img file to a known directory. Preferred Desktop or same as Download directory.
I found the etcher to be the best tool to flash raspbian image onto SD card. its open-source and absolutely free and dead easy to use, download from here https://www.balena.io/etcher/ .

![](https://miro.medium.com/max/700/1*FcPfPca2eVFf4nWh2o5NkA.jpeg)

After successful flashing of Raspbian, again mount the SD card and ignore all the prompts asking to format the SD card etc. You will see a partition named BOOT . In BOOT partition edit the config.txt and cmdline.txt as follows: insert enable_uart=1 at the end in config.txt and check for console=serial0,115200 in cmdline.txt. 

![](https://cdn.sparkfun.com/r/600-600/assets/learn_tutorials/7/6/0/Headless_Raspberry_Pi_screen_01.png)

![](https://cdn.sparkfun.com/r/600-600/assets/learn_tutorials/7/6/0/Headless_Raspberry_Pi_screen_02.png)

Also if you wish to access pi over ssh create a blank file name ssh in the BOOT partition.

![](https://1.bp.blogspot.com/-Jb20yN6BWmA/WKAl2kkdPQI/AAAAAAAAWqE/-f3632YwRP803KSQLl8GM9ztt-j8kMbSQCLcB/s1600/put-ssh-on-boot-partition-raspbian-jessie.png)

Save the changes and eject the card.

## 3. Connecting USB-TTL converter and Pi
Since we are setting up a headless we need something to display output or send input to it. One another way of setting up headless pi is enabling ssh and creating wpa_supplicant.conf file to connect it to a Wifi network and the login remotely using ssh to complete the setup.
But, in this method we will be using a simple USB-TTL converter or module to interact with raspberry pi . You can find it for cheap on amazon or local DIY shop.

You may need to install USB driver.  
https://www.usb-drivers.org/ft232r-usb-uart-driver.html

![](https://miro.medium.com/max/500/1*7-dEskbPqJ_bc6jDmRCmog.jpeg)

![](https://cdn.sparkfun.com/r/600-600/assets/learn_tutorials/7/6/0/Raspberry_Pi_Serial_Connections.png)

Remark : USB-TTL converters are based on CP2102 or PL-2303 ICs . Recently to stop counterfeits of PL-2303 the prolofic technology made all the cheap copies of PL-2303 garbage by some signature check in driver. There is a hack available, will post link for that in the bottom.
Raspberry pi gpio headers have UART pins as shown in image. For more detailed information about these pins and other refer to https://pinout.xyz/pinout/uart .
https://pinout.xyz/pinout/uart
You may or may not connect the 5v/3.3v supply from converter to Pi if you are powering Pi through USB port but connecting Ground is must else it wont work.
Remember to connect the Rx-Tx pair in cross patern meaning the Rx pin of pi i.e. pin no.10 will connect to Tx of converter and Tx pin of pi i.e.8 will connect to Rx pin of converter.

## 4. Connecting USB-TTL converter with Putty
I will use this amazing tool , Putty to communicate with Pi. Download it from here https://www.putty.org/ .
Select Serial as connection type. In the Serial line type in the COM port your converter is connected to. To find that open device manager and look for ports(COM & LPT) . Mine is COM3. Change the baud rate to 115200 and open the session.
Power on your pi and you will see kernel messages and after booting it will ask for login credentials. By default its pi and raspberry as username and password.

![](https://cdn.sparkfun.com/assets/learn_tutorials/7/6/0/Headless_Raspberry_Pi_screen_03.png)

![](https://miro.medium.com/max/661/1*cBKoAgVia18jIt1RLZEE8Q.jpeg)

## 5. Wifi setting
There are two methods to setup wifi.  
Now you can connect to wifi by running the sudo raspi-config and selecting Network and then Wifi.
### Method1: raspi-config

![](https://t1.daumcdn.net/cfile/tistory/992309475B4211FC2C)  
![](https://t1.daumcdn.net/cfile/tistory/991222475B4211FD2E)  
![](https://t1.daumcdn.net/cfile/tistory/997DEC475B4211FD25)

OR
### Method2: Edit config
You can set up wifi by editing wpa_supplicant.conf file

vi /etc/wpa_supplicant/wpa_supplicant.conf  
or  
nano /etc/wpa_supplicant/wpa_supplicant.conf  


![](https://t1.daumcdn.net/cfile/tistory/995F834F5B4213E433)

After setup reboot raspberry.

## 6. Check IP address

ifconfig

![](https://t1.daumcdn.net/cfile/tistory/99F70B495B42208425)


## 7. SSH with IP address

![](https://t1.daumcdn.net/cfile/tistory/996F25495B4221241D)