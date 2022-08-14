Jetson Nano B01 board is used for many projects and Some projects Need UART communication protocol alongside their main core; Jetson Nano board is equiped with UART pins on their **J41 Header** (40-pin part) to fulfill it. Unfortunately Nvidia forums are full of people having problem using this feature and no solid solution is found. As I was working on my project, i encountered problems like others; so i made some tests and figured that transmitting pin(TX) is making troubles in sending data and received data in destination is corrupted. 
 
**Receiving pin(RX) is working well and i didn't encounter any problem; So feel free to use this pin for receiving data( /dev/ttyTHS0 is the file you need to use if you're wondering).**

![H39f5931562854652b8d102a66ab900d0k](https://user-images.githubusercontent.com/90511698/184549726-992888b9-62f6-4139-9bc2-e8bce52d127d.jpg)

# Solution
It seems that the problem is mostly a Hardware problem in TX pin; As receiving is doing well but transmitting always carried corrupted data and software changes did no good. So this is not a solution for those pins exactly; Actually its an alternative way to establish UART communication. 

Jetson Nano board provided Another UART pins on **J50 Heaader** ( Button Header) as Serial terminal port( like old physical terminals ). So as long as you don't break down your other ways to use this board( ruining every port to connect to a display ), or purposefully use these pins as serial terminal, you wont need them. But these pins are automatically occupied by kernel as serial terminal at every boot; So to practically use these pins, you need to enter some commands:

    sudo systemctl stop nvgetty.service
    sudo systemctl disable nvgetty.service
    sudo systemctl stop serial-getty@ttyS0.service    #very important, this is the service that occupied the pins
    sudo chgrp dialout /dev/ttyS0
    sudo chmod 666 /dev/ttyS0

Aftering running the commands, you can use these pins to establish communication.

> Notice: As i mentioned earlier, kernel automatically occupies them after every boot, So **you need to run those commands every time**.
If you're having problem with that, you can use the shell that i provided. It will run these command automatically after every boot.

Place the shell script in **~/** directory then run these commands:

    sudo chmod +x Jetson-shell.sh
    crontab -e

If this is the first time you're using crontab, it will ask you to choose a text editor. 

Copy this to the opened file:

    @reboot Jetson-shell.sh

Now you're ready to go. 

Any comments or suggestions are welcome.
