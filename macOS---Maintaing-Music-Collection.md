On Windows, the simplest and most effective way to maintain a large music collection (30.000+ tracks) is pretty straightforward, one would simply use [foobar 2000](https://www.foobar2000.org/) as an audio player, [Mp3Tag](https://www.mp3tag.de/en/) for mass tagging all things that are somehow inconvenient in foobar 2000, and [Excat Audio Copy](http://www.exactaudiocopy.de/) to transfer CDs to the HDD. They're all free software, high quality and extremely powerful.

Alas, even in 2018 there is nothing remotely similar on macOS  - however, I'm afraid that some people who never dug deep into foobar 2000 or Mp3tag would not be able to understand that. Here I try to document a few things I found out listening to music and attempting to tend to my collection on my macbook over the last couple of years.

## Music Player

### iTunes

For most intents and purposes it's not a good idea to use anything else than iTunes as a music player application (unless you want to play music from a network share that is not always present, in that case you're pretty much lost with iTunes).

You have to go to settings - Advanced and uncheck both "Keep iTunes Media folder organized" and "Copy files to iTunes Media folder when adding to library", otherwise iTunes messes up you files. 

I use TrackSift for removing files from the iTunes library, and Song deDuper to identify duplicates.

### Alternatives

There is also VOX, which is good, but recently overly focussed on their Cloud services.  And of course you can use Wine and run foobar 2000, and I did that for a while, but the differences in how the keyboard works, the lack of unicode support in filenames (which leads to broken filenames for all non asci-characters) and also the mayor annoyance of having to navigate the filesystem from the root folder in each and every file dialog drove me away from that solution again.

## Tagging

Tagging on macOS is a sad state of affairs. All tags would of course need to take into account iTunes' idiosyncrasies. Tagging in iTunes is rather limited and gets on your nerves quite fast. No support for mass tagging from discogs, no no formatters or templates, no reading tags from filenames, no renaming or moving files based on tags. I mean, come on, we had that on Windows around 15 years ago. 


### Mp3Tag

I set up Mp3Tag through Wine, which helps me with some stuff I cannot get done otherwise, mostly larger-scale renaming/retagging ob multiple  (English!) artists' files.




### Tagr

[Tagr](http://entwicklungsfreu.de/tagr.html) by Harald Schubert is a pleasure to use, it and besides setting all common tags (bot nothing more!) it allows renaming files and loading artwork and tags from discogs and Amazon, but it has a few shortcomings that make it of little use to me beyond getting tags from discogs for some of my rarer CDs:

- it does not support leading zeroes in file names, which I need because some of my players would play an album in the wrong order then, e.g. my car stereo, or my kids' little media player.
- it does not allow for setting a template that would move files to subfolders
- it does not allow for adding the CD-number to the file name 

### Kid3

[Kid3](https://kid3.sourceforge.io/) is an open source application that can do lots of powerful manipulations, e.g. template-based extraction from filename to tags, tag sanitation, and it also can also rename files, with leading zeroes in track number. 

It also has a few problems, tough:

- the GUI is ok, but not great
- no support for moving files to subfolders. 

I use Kid3 for all renaming that does not require the CD number. 

## ID3 Editor

For a while I used ID3 Editor, because it would at least allow me to set tags from filenames for an entire album. However, it's not very user friendly.


### TriTag 

TODO