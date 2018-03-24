## Active Cooling

According to various sources (reddit etc.) all small fans used to cool the RPi are noisy. Which is to be expected, because small fans are noisy. If you want a silent fan, get a big one and have it run as slow as possible. So active cooling is apparently not an option for things like an overclocked retropie gaming rig.

## Passive Cooling 

[This guy](https://github.com/superjamie/lazyweb/wiki/Raspberry-Pi-Cooling) says basically don't bother with small heatsinks, they don't cool much.

There's a growing number of passive cooling cases for the RP, all built around the same idea. One (or several) parts of an aluminum case make physical contact with the CPU (and in some cases also the LAN/USB-Controller and the RAM on the bottom), so the complete case becomes a heatsink. Between the case and the chips thermal paste or a thermal pad is applied, the cases are screwed shut. Usually a piece of plastic or neoprene sits between the bottom of the  case and the bottom of the RPi.

You can expect a full metal case to reduce the range of the WiFi and Bluetooth module in the RPi 3, so maybe you need to add USB dongles to compensate for that.

There's five basic designs I found when researching this in March 2018:

### The Flirc Raspberry Pi Case

The Flirc Raspberry Pi Case comes in 2 variants, an older one, and [a newer one](https://flirc.tv/raspberry-pi-case-gen2), which currently sells for €13 on the Flirc website and for around €20 on Amazon or Ebay in Europe. Both variants can accommodate a RPi model 2 or 3, but the newer variant makes is easier to remove the microSD card on the RPi model 3, as the slot is not spring loaded in the RPi 3.

The Flirc case has a plastic bottom, and a plastic sheet on top of the top shell (which can easily be removed). The case only cools the CPU.

![The Flirc Case](https://flirc.tv/image/cache/catalog/Flirc%20Raspberry%20Pi%20Case%20Gen2/Pi%20Case%20Back%20-%20Square-500x500.png)

In the middle you can see the big "column" of the case that transports the heat away from the CPU. What you cannot see in the picture, however (you'd need to remove the plastic from the top), is that the column is hollow, I guess the case is cast and not milled.

![Flirc Case open](http://raspi.tv/wp-content/uploads/2014/11/FLIRC-case-open_700.jpg)

The first generation of the Flirc case also comes in a [Kodi-branded variant](https://flirc.tv/raspberry-pi-case-ke), which is otherwise identical and sells for €8.

Here's some tests with the Flirc case that demonstrate how a RPi runs about 15-20°C cooler than with a simple heatsink (or no heatsink at all):

- <https://youtu.be/HYwW_kcIs9k?t=380>
- <https://youtu.be/VYGl6y4ccko?t=423>

The flirc is available at around $15-20, but currently hard to get in Europe.

## The BICU Case

The BICU is made entirely out of aluminum, no plastic involved. It's usually available on Amazon or Ebay for around $10-$12.

![](https://www.amazon.com/BIQU-Aluminum-Raspberry-Case-Enclosure/dp/B01H8L4EM8)

As you can see, the BIQU also cools the RAM (the small protruding piece on the bottom of the case) and the USB/Ethernet. However, the surface actually touching the CPU is much smaller than with the Flirc case, also you can see the surface is not even. I found no tests that show how this translates to cooling power, but the column touching the CPU is solid, not hollow like in the Flirc case. The amount of aluminum connecting the CPU to the rest of the case might roughly be the same. on both cases.

![BIQU case open](https://images-na.ssl-images-amazon.com/images/I/61%2BSMlMMkLL._SL1000_.jpg)

On ebay there's also some BIQU ripoffs from China for as low as $6, some of which have an even smaller surface touching the CPU, so if you can't how it looks in the pictures, I'd not recommend to buy them. The BIQU and the ripoffs are painted, some people recommend to sand down the paint where the case touches the chips. AFAIK Cases don't come with thermal paste, so make sure to get your own (non-metal paste is recommended, otherwise you might end up short circuiting your RPi board if you apply too much).

### Ultra Thin Case

[This case](https://www.ebay.de/itm/Black-Thin-Aluminum-Alloy-Metal-CNC-Enclosure-Case-DIY-For-Raspberry-Pi-3B-2B-B/273121073853?_trkparms=aid%3D111001%26algo%3DREC.SEED%26ao%3D1%26asc%3D50928%26meid%3D7cce5d1f72b640659911a68358596d7f%26pid%3D100033%26rk%3D8%26rkt%3D8%26sd%3D253487693489%26itm%3D273121073853&_trksid=p2045573.c100033.m2042) (also [here](https://www.ebay.de/itm/1PCS-Ultra-thin-Aluminum-Alloy-CNC-Case-for-Raspberry-Pi-3-Model-B-2-B-B/173217859293?hash=item285496c6dd:g:EZ8AAOSwygtaqitS)) is around € 16 on ebay, it's CNC anodized aluminum, and the smallest case I've seen.

![](https://i.redd.it/jt4yl0y1q5cx.jpg)

![](https://www.audiophonics.fr/20425-large_default/aluminium-ultra-thin-case-kit-for-raspberry-pi-3-pi-2.jpg)

It's available in silver and black. What you cannot see in the pictures is that it comes with two thermal pads so that the case cools both the CPU and the RAM. The area touching the CPU and RAMS are slightly protruding from the case, and have the same size as the chips. This looks like an excellent cooling solution, but I have no sources to back that up. 

This case might be an ideal choice when using a DAC hat on the GPOI.

### The Mechatronics Arts RPi case

[This case](https://www.mechatronicsart.com/product/raspberry-pi-3-aluminum-case/) is a high-end solution made from a block of CNC-milled aluminum. It's usually €30 (49CDN) but at the moment it goes for €22 (35 CDN) (add postage from Canada on top, which is another €10 for shipping to Europe within 6-10 business days).

![](https://www.mechatronicsart.com/wp-content/uploads/2016/11/MARPIE-001-Overview.jpg)

Cooling is impressive, [their FAQ](https://www.mechatronicsart.com/product/raspberry-pi-3-aluminum-case/) claims: 

> We measured Temperatures around 57C measured under full load (SETI@home launched under BOINC) with the Mechatronics Art aluminum enclosure using a Raspberry Pi 3 Model B with an ambiant temperature of 33C. Comparison with the same test conditions using two small alu heatsinks attached directly onto chips, measured temperature was 83C. Without any cooling system, measured temperature rose above 93C.

The area touching the chips is large, as you can see here (the columns are solid):

![](https://d3s5r33r268y59.cloudfront.net/30254/products/thumbs/2016-11-21T22:03:57.597Z-Assem4.299.jpg.855x570_q85_pad_rcrop.jpg)

In case you wonder, the button is a hard reset that is supplied with the case. It also comes with an extra set of thermal pads. 


### The Wicked Aluminium Case

The most expensive of the lot is the [Wicked Aluminum Pi Holder (Pi 3) Case with Heat Dissipation](https://wickedaluminum.com/products/pi-holder-pi-3-case-w-heat-dissipation), which is currently €50 (64 USD) plus shipping.

![](https://cdn.shopify.com/s/files/1/0747/1887/products/DSC04244_1024x1024.jpg?v=1486071387)

The case makes physical contact with the CPU, LAN/USB chip, and RAM, and comes with a bit of thermal paste.

![](https://cdn.shopify.com/s/files/1/0747/1887/products/DSC04247_1024x1024.jpg?v=1486071387)

The top usually carries an nice engraving of the Raspberry Pi logo:

![](https://cdn.shopify.com/s/files/1/0747/1887/products/DSC05532_PS_1024x1024.jpg?v=1486071396)

According to [this video](https://www.youtube.com/watch?v=mBSfb6vlfKo&t=322s), the same RPi running 20 minutes with all four cores at 100% was 65°C in a Flirc case, and 46°C in a Wicked case. That is impressive.


## Closing Thoughts

My favorite in terms of build quality and expected cooling performance is the Metatronics Arts, which I was just about to order from Canada (and wait around 2 weeks for it to arrive) when I discovered a used RPi model 3 in a Wicked case on ebay in Germany, which was delivered two days later. So the Wicked case is the only one I have ever held in my hand, and I found it is a quality piece of work.

Given that even the "expensive" cases (Mechatronics Ars and Wicked) are in fact rather cheap, I would not go for a BIQU or a Flirc (which I personally dislike because of the plastic cover on top). I would expect the Ultra Thin case (for roughly the same price as the Flirc) to have better cooling performance, although the Flirc would probably a better job of protecting the RPi. Given that the Mechatronics Arts case is only €16 more (including postage), I'd pick that for applications that need serious cooling power. 
