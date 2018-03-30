
## Flirc Remote

The Flirc USB translates remote control buttons into keyboard keypresses. You set up a profile with the Flirc GUI (e.g. on Mac or Windows), which then is stored in the Flirc. You can then plug the Flirc into another device, where it registers as a keyboard. A profile is just a set of translations from remote button presses to keypresses. The Flirc gen 2 can also use macros and long button presses. 

- <https://support.flirc.tv/hc/en-us/articles/203633465-Installing-Flirc-GUI-on-Linux-Debian->
- <https://support.flirc.tv/hc/en-us/articles/200949338-Flirc-not-working-as-expected-with-Raspberry-Pi>
- <http://forum.flirc.tv/>
- [info on the flirc (1st gen)](https://kodi.wiki/view/FLIRC)
- differences between Flirc gen 1 and gen 2 appears to be that gen 2 can to multikey macros. see macOS [GUI releasenotes](https://flirc.tv/software/release/gui/mac/releasenotes.html) which lists different firmware versions for gen 1 and gen 2, in versions 2.5.0/1 and and then again just [fw] after that. 
- [set up flirc and XMBC on RPi](https://www.modmypi.com/blog/how-to-raspberry-pi-media-centre-with-flirc-remote-set-up)

## Audio Cards

There's a variety of audio hats for the RPi, but most of them would require a custom case, and I have no idea what the sound quality is. So unless somebody proves this with a blind test, I tend to believe that [Anything Above $2 Buys More Features, Not Better Quality](http://www.tomshardware.com/reviews/high-end-pc-audio,3733-19.html)

- [HiFiBerry](https://www.hifiberry.com/products/) ($35)
- [phatDAC](https://shop.pimoroni.de/collections/raspberry-pi/products/phat-dac) ($15)
- [PiDAC+](https://shop.pimoroni.de/collections/raspberry-pi/products/pi-dac) ($30) and the [Pibow Audio Case](https://shop.pimoroni.de/products/pibow-audio) ($15)

Those two appear to work without any configuration on the RPi, and are reasonably close to $2:

- [Logilink USB](https://www.pollin.de/p/usb-2-0-5-1-audiocontroller-720945)
- [USB Audio I/O](https://shop.pimoroni.de/collections/raspberry-pi/products/usb-soundcard)


## RPi Media Server Software

- [OpenELEC](https://openelec.tv/)
- <https://osmc.tv/>
- [Kodi](https://kodi.tv/) (formerly XMBC)
- <https://mediaexperience.com/raspberry-pi-xbmc-with-raspbmc/>
- [AdaFruit Media Center Kit](https://www.adafruit.com/product/3114)
- <https://www.einplatinencomputer.com/raspberry-pi-media-center-distributionen-im-ueberblick/>
- <https://lifehacker.com/5929913/build-a-xbmc-media-center-with-a-35-raspberry-pi>
- <https://www.max2play.com/>
- <https://volumio.org/>


## PRi as Audio Player / Streamer

-   <https://parttimeaudiophile.com/2015/05/23/review-raspberry-pi-2-as-music-streamer/>
-   [some suggestions on reddit](https://www.reddit.com/r/raspberry_pi/comments/2hv4c7/foobar_player/):
    -   mpd and frontends
    -   cmus
-   [phatDAC](https://www.pollin.de/p/raspberry-pi-phat-dac-810627?&gclid=CjwKCAjw7tfVBRB0EiwAiSYGMxrQAL_88wLKQc7UtL5H4G6RBBebvlMx9ABDgcnocWUXjTAA92YBERoCU7gQAvD_BwE)
-   <http://foobar-users.de/index.php?topic=4708.0>
-   <http://www.superbestaudiofriends.org/index.php?threads/building-a-raspberry-pi-based-streamer-a-guide-for-the-nervous.3969/>
-   <http://www.rpimusicplayer.com/>
-   <https://www.hifiberry.com/build/documentation/setting-up-volumio-to-get-great-audio/>
-   <https://www.max2play.com/audioplayer/>
-   <https://lifehacker.com/build-a-touchscreen-music-player-with-a-raspberry-pi-1700721764>
-   <https://pimylifeup.com/raspberry-pi-music-player/>
-   <https://www.raspberrypi.org/forums/viewtopic.php?t=88088>
-    <https://www.allo.com/sparky/capacitance-multiplier.html>
-    [some RPi Screens](https://www.meccanismocomplesso.org/en/quale-schermo-lcd-scegliere-per-il-raspberry-pi-lcd-touch-screen/)
[This 3 years old instructable](http://www.instructables.com/id/Raspberry-Pi-Media-Player/) recommends [volumio](https://volumio.org/) over [runeaudio](http://www.runeaudio.com/) because the latter was allegedly buggy and hard to set up. Both players use a Web-Based-UI. Volumio sells weird stuff like the iFi iPurifier2 (which I think is one of many elaborate scams targeted at the "audiophiles" community, just like USB DACs and the like, see [this article](https://audiosciencereview.com/forum/index.php?threads/review-and-measurements-of-ifi-ipurifier-s-pdif-digital-audio-filter.2189/) for some background on the older iFi iPurifier S/PDIF Digital Audio Filter, but I digress…).
- <https://computers.tutsplus.com/articles/using-a-usb-audio-device-with-a-raspberry-pi--mac-55876>
- <http://www.instructables.com/id/Raspberry-Pi-as-Hi-Fi-player-with-RuneAudio/>
- <https://computers.tutsplus.com/articles/using-a-raspberry-pi-as-an-airplay-receiver--mac-54316>
- <http://www.runeaudio.com/>







