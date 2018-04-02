Before 2010, on a Windows system, the simplest and most effective way to maintain a large music collection (30.000+ tracks) was pretty straightforward, one would simply use [foobar 2000](https://www.foobar2000.org/) as an audio player, [Mp3Tag](https://www.mp3tag.de/en/) for mass tagging all things that are somehow inconvenient in foobar 2000, and [Exact Audio Copy](http://www.exactaudiocopy.de/) to transfer CDs to HDD. They're all free software, high quality and extremely powerful.

Alas, even in 2018 there is nothing remotely similar on macOS  - however, I'm afraid that some people who never dug deep into foobar 2000 or Mp3tag would not be able to understand that. Here I try to document a few things I found out listening to music and attempting to tend to my collection on my macbook over the last couple of years.

## Music Player

### iTunes

For most intents and purposes it's not a good idea to use anything else than iTunes as a music player application (unless you want to play music from a network share that is not always present, in that case you're pretty much lost with iTunes).

You have to go to settings - Advanced and uncheck both "Keep iTunes Media folder organized" and "Copy files to iTunes Media folder when adding to library", otherwise iTunes messes up you files. 

I use TrackSift for removing files from the iTunes library, and Song deDuper to identify duplicates.

### Alternatives

There is also VOX, which is good, but recently overly focussed on their Cloud services.  And of course you can use Wine and run foobar 2000, and I did that for a while, but the differences in how the keyboard works, the lack of unicode support in filenames (which leads to broken filenames for all non asci-characters) and also the mayor annoyance of having to navigate the filesystem from the root folder in each and every file dialog drove me away from that solution again.

## Tagging and sorting

Tagging on macOS is a sad state of affairs. All tags would of course need to take into account iTunes' idiosyncrasies. Tagging in iTunes is rather limited and gets on your nerves quite fast. No support for mass tagging from discogs, no no formatters or templates, no reading tags from filenames, no renaming or moving files based on tags. I mean, come on, we had that on Windows around 15 years ago. 


### Bliss

[Bliss](https://www.blisshq.com) is a tool to clean up your music collection. It's written in Java and controlled via a browser, which means it does not only run on Mac, Windows and Linux, but also on your QNAP or Synology NAS. It appears that Bliss has a lot of thought put into into it, and a great [blog about music library management](https://www.blisshq.com/music-library-management-blog/) as well as a free [music library management ebook](https://www.blisshq.com/music-library-management-ebook.html). Comparing what I've read with my own experience in maintaining a large music library myself, and discussing the topic with likeminded people, I think that advice is sound, and I'm happy somebody put this into software.

Bliss scans your music library and identifies problems according to rules you set:

- missing or wrongly formatted cover art
- file paths
- tags
-  tag types (ID3v2, ID3v1)

Bliss can then autocorrect those problems or prompt for manual fixes. On my Macbook Pro, Bliss was awfully slow to scan even a small collection of around 20GB, but ultimately that does not matter because you can do this overnight, or directly on your NAS. At $69 for the unlimited version (with a year of updates) Bliss is a steal for anyone with a large music collection, because it will save you countless hours of tedious manual work.

Here's what I found after a couple of hours playing with Bliss:

- it does a few things very well (moving files according to simple - not complex - rules, handling artwork, identifying missing tags, cleaning up tags)
- it's slow (this is why finding out all this this took a couple of hours)
- the latest version has a few very annoying bugs
- there's no structured documentation on the web, just FAQs with comments and a lot of blog posts, so it's really hard to figure out how to do the more advanced stuff.
- it does not appear to support multiple renaming schemes, which is rather sad


### MusicBrainz Picard

[MusicBrainz Picard](https://picard.musicbrainz.org/) is a cross-platform music tagger written in Python. Picard supports CD lookups and uses audio fingerprints to indentifiy music that does not contain  metadata. 

### Mp3Tag

I set up Mp3Tag through Wine, which helps me with some stuff I cannot get done otherwise, mostly larger-scale renaming/retagging ob multiple  (English!) artists' files.

### Tagr

[Tagr](http://entwicklungsfreu.de/tagr.html) by Harald Schubert is a pleasure to use, it and besides setting all common tags (bot nothing more!) it allows renaming files and loading artwork and tags from discogs and Amazon, but it has a few shortcomings that make it of little use to me beyond getting tags from discogs for some of my rarer CDs:

- it does not support zero-padded track numbers in file names, which I need because some of my players would play an album in the wrong order then, e.g. my car stereo, or my kids' little media player.
- it does not allow for setting a template that would move files to subfolders
- it does not allow for adding the CD-number to the file name 

### Kid3

[Kid3](https://kid3.sourceforge.io/) is an open source application that can do lots of powerful manipulations, e.g. template-based extraction from filename to tags, tag sanitation, and it also can also rename files, and pad track numbers with zeroes. 

It also has a few problems, tough:

- the GUI is ok, but not great
- no support for moving files to subfolders. 

I use Kid3 for all renaming that does not require the CD number. 

### ID3 Editor

For a while I used ID3 Editor, because it would at least allow me to set tags from filenames for an entire album. However, it's not very user friendly when it comes to tagging more than one or two albums.

### TriTag 

TriTag is a simple template based tagger, you can extract tags from a filename or from freedb, and you can rename files from metadata.It does not allow for zero padding track numbers, or moving files into subfolders.


## CD-Rippers

### Max

TODO

### XLD

TODO


