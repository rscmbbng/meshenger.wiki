![](http://stuff2233.club/~meshenger/sneaker-net/IMG_1907_k.jpg)

#    Warez, Not to be confused with Juárez.
 http://en.wikipedia.org/wiki/Warez






***

### Introduction

The [sneakernet](http://en.wikipedia.org/wiki/Sneakernet) implementation of Meshenger is a perfect demonstration of it's flexibility. It consists of a running shoe with built in battery and wireless router running Meshenger. It automatically syncs its content when encountering another Sneakernet node, allowing you to share a large amount files, theoretically all over the world.

It works out of the box, which doubles as a docking-station.

"Sneakernet, join the race"


### Gathering materials
* shoes (preferably with 'air')
* [cheap USB lipo powerbank 2500mAh](http://www.artimbilgisayar.com/index.php?route=product/product&product_id=245) (charges and discharges at the same time)
* 2x micro usb b
* openwrt compatible router, for example [TP-Link TL-WR703N](http://wiki.openwrt.org/toh/tp-link/tl-wr703n)
* optional: [shake flashlight](http://www.amazon.com/Forever-Light-Shake-Flashlight/dp/B000BPJ262) to charge the battery while walking/running



### Step by step process

![](http://stuff2233.club/~meshenger/sneaker-net/1.jpg)
Our victim.

![](http://stuff2233.club/~meshenger/sneaker-net/powerbank.jpg)
Our battery.

![](http://stuff2233.club/~meshenger/sneaker-net/IMG_0104.jpg)
Cut of the bottom sole.

![](http://stuff2233.club/~meshenger/sneaker-net/IMG_0104.jpg)
Cut of the bottom sole.

![](http://stuff2233.club/~meshenger/sneaker-net/IMG_0115.jpg)
Cut far enough to accommodate the lipo battery and the router.

![](http://stuff2233.club/~meshenger/sneaker-net/IMG_0127.jpg)
Use a Dremel or similar to make some room in the sole.

![](http://stuff2233.club/~meshenger/sneaker-net/IMG_0142.jpg)
Check if it fits!

![](http://stuff2233.club/~meshenger/sneaker-net/IMG_0144.jpg)
It does!

![](http://stuff2233.club/~meshenger/sneaker-net/IMG_0145.jpg)
To add some protection and support for your feet, reuse the routers case!

![](http://stuff2233.club/~meshenger/sneaker-net/IMG_0152.jpg)
Once everything fits, the sole will be glued together (with contact-glue) again.
So we need to add a cable to charge the battery without demolishing the shoe (again).

![](http://stuff2233.club/~meshenger/sneaker-net/IMG_0153.jpg)
Cut up a proprietary usb extention cord, route it though the sole of the shoe. 

![](http://stuff2233.club/~meshenger/sneaker-net/IMG_0155.jpg)
On the other side of the usb extention, solder a micro usb b connector to be able to charge the battery. 


![](http://stuff2233.club/~meshenger/sneaker-net/IMG_0158.jpg)
We soldered another micro usb b connector (the white cable) directly to the battery's charging circuits' usb port that will power the router.

![](http://stuff2233.club/~meshenger/sneaker-net/IMG_0164.jpg)
Test charge the contraption!

![](http://stuff2233.club/~meshenger/sneaker-net/IMG_0173.jpg)
Drill a hole in the original router's case to show the LED!

![](http://stuff2233.club/~meshenger/sneaker-net/IMG_0189.jpg)
Glue the sole back on the shoe, using contact-glue.

![](http://stuff2233.club/~meshenger/sneaker-net/IMG_0191.jpg)
Done!








### Software adjustments
Meshenger codebase supports syncing of every kind of file. Only the web interface (webapp.html) needs to be modified to accommodate file listing.