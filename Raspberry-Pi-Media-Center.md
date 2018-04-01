
## Flirc Remote

The Flirc USB translates remote control buttons into keyboard keypresses. You set up a profile with the Flirc GUI (e.g. on Mac or Windows), which then is stored in the Flirc. You can then plug the Flirc into another device, where it registers as a keyboard. A profile is just a set of translations from remote button presses to keypresses. The Flirc gen 2 can also use macros and long button presses. 

- <https://support.flirc.tv/hc/en-us/articles/203633465-Installing-Flirc-GUI-on-Linux-Debian->
- <https://support.flirc.tv/hc/en-us/articles/200949338-Flirc-not-working-as-expected-with-Raspberry-Pi>
- <http://forum.flirc.tv/>
- [info on the flirc (1st gen)](https://kodi.wiki/view/FLIRC)
- differences between Flirc gen 1 and gen 2 appears to be that gen 2 can to multikey macros. see macOS [GUI releasenotes](https://flirc.tv/software/release/gui/mac/releasenotes.html) which lists different firmware versions for gen 1 and gen 2, in versions 2.5.0/1 and and then again just [fw] after that. 
- [set up flirc and XMBC on RPi](https://www.modmypi.com/blog/how-to-raspberry-pi-media-centre-with-flirc-remote-set-up)

## Audio Cards

The build in sound card of the RPi is not very good, so there's a variety of audio hats for the RPi, but most of them would require a custom case, and I have no idea what the sound quality is. So unless somebody proves this with a blind test, I tend to believe that [Anything Above $2 Buys More Features, Not Better Quality](http://www.tomshardware.com/reviews/high-end-pc-audio,3733-19.html)

- [HiFiBerry](https://www.hifiberry.com/products/) ($35)
- [phatDAC](https://shop.pimoroni.de/collections/raspberry-pi/products/phat-dac) ($15)
- [PiDAC+](https://shop.pimoroni.de/collections/raspberry-pi/products/pi-dac) ($30) and the [Pibow Audio Case](https://shop.pimoroni.de/products/pibow-audio) ($15)

Those two appear to work without any configuration on the RPi, and are reasonably close to $2:

- [Logilink USB](https://www.pollin.de/p/usb-2-0-5-1-audiocontroller-720945)
- [USB Audio I/O](https://shop.pimoroni.de/collections/raspberry-pi/products/usb-soundcard)

Two potentially interesting articles:

- [Using a USB audio device with Raspberry Pi](https://computers.tutsplus.com/articles/using-a-usb-audio-device-with-a-raspberry-pi--mac-55876)
- [set up RPi as Airplay Receiver](https://pimylifeup.com/raspberry-pi-airplay-receiver/) (using [Shairport Sync](https://github.com/mikebrady/shairport-sync))

### Audio Quality and PSU

The power supply used to drive the RPi may play a role in audio quality (switching noise etc.). [Here's a comparison](http://theartofsound.net/forum/showthread.php?43277-iFi-iPower-for-Raspberry-PI&p=737514#post737514) that includes the [iFi iPower](Accessory – iPower - iFi Audio), which comes with such an amount of crappy audiophile-targeted marketing that I personally find it hard to give them money. The [RAVPOWER desktop chargers](https://www.ravpower.com/cell-phone-accessories.html#desktop-chargers.html) are also less noisy than your usual cheap PSU.

## Touch screens for the RPi

Here's an [overview over some LCD touch screens for the RPi](https://www.meccanismocomplesso.org/en/quale-schermo-lcd-scegliere-per-il-raspberry-pi-lcd-touch-screen/), although most audio players/streamers can be remote-controlled via a web interface or an app.

## RPi Media Center Software

### OSMC

[OSMC](https://osmc.tv/)  is a free and open source media center software that plays music, movies, TV shows and photos. It's usually connected to a screen. [AdaFruit Media Center Kit](https://www.adafruit.com/product/3114) is based on OSMC.

### Kodi (formerly XMBC)

[Kodi](https://kodi.tv/)  is a free and open source media center software that plays music, movies, TV shows and photos. It has lots of add-ons, and can be controlled via a web browser or mobile apps, but apparently it can not run as a headless audio player.

Kodi can be installed as a package in any RPi OS, it's even supported in retropie. [OpenELEC](https://openelec.tv/) (Open Embedded Linux Entertainment Center) is a small Linux based OS that turns a computer into a Kodi media center "home theater machine". 

- <https://mediaexperience.com/raspberry-pi-xbmc-with-raspbmc/>
- <https://lifehacker.com/5929913/build-a-xbmc-media-center-with-a-35-raspberry-pi>

## Audio Player (headless)


[some info on Reddit](https://www.reddit.com/r/raspberry_pi/comments/57xwaz/pi_musicbox_vs_volumio_vs_rune/)


### RuneAudio

[RuneAudio](http://www.runeaudio.com/) is a headless audio player for embedded systems (including the RPi), free and open source. It plays music from local USB drivers, network mounts (NAS)
 or internet streams, and is remotely controlled through a responsive web app or any mod client (dedicated Android and iOS apps are planned for the future). It runs on "RuneOS" (based on Arch Linux), so it has to be a dedicated installation.

- <http://www.instructables.com/id/Raspberry-Pi-as-Hi-Fi-player-with-RuneAudio/>

### Pi Music Box

[PI Music Box](http://www.pimusicbox.com/) is an image to turn the RPi into a headless music streamer, controlled by a web interface or an mod client. It streams from most cloud services (except Apple Music, but who cares for that?), local (SD-card or USB) and networked music files, and web radios. 

### Volumio

[Volumio](https://volumio.org/) is a free and open source Linux distribution with headless audio player targeted at audiophiles. Volumio plays local or networked music, or streams from the usual cloud services and is controlled via a web interface.

On their website, Volumio sells also some weird stuff like the iFi iPurifier2 (which I think is one of many elaborate scams targeted at the "audiophiles" community, just like some of the "audiophile" USB DACs and the like, see [this article](https://audiosciencereview.com/forum/index.php?threads/review-and-measurements-of-ifi-ipurifier-s-pdif-digital-audio-filter.2189/) for some background on the older iFi iPurifier S/PDIF Digital Audio Filter, but I digress…).

**First Test**:  Volume is simple to install, and the web GUI allows for 

### max2play Audioplayer

[max2play](https://www.max2play.com/) is a Linux distribution for media centers and home automation. It comes with several [audio players](https://www.max2play.com/audioplayer/) that can be controlled via m2p's web interface.

### MoOde Audio

[MoOde Audio](http://moodeaudio.org/) is only guaranteed to run on Raspbian Stretch Lite. 

