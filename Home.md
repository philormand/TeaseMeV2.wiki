Welcome to the TeaseMeV2 wiki!
### Content
[[XML Nodes|XML Nodes]]  
[[Java Script|Java Script]]  
[[Requested Enhancements|Requested Enhancements]]  
[[Examples|Examples]]  
[[Download|Download]]  
### Description
**GuideMe** (TeaseMeV2) is the follow up to the popular TeaseMe viewer (TeaseMeV1).  
GuideMe is Java based and uses VLC Media Player for audio and video.
### Features
**New features**
- Supported OS: Windows 32-bit and 64-bit
- Support for Javascript and HTML forms in guides
- Save/Load the state of a guide 
- Global user preferences
- Support for guide specific preferences and variables
- Left pane is a browser window and supports animated gifs and streaming content
- New variable metronome (uses java midi)
- New Debug mode (activate under preferences)

**Supported features from TeaseMeV1**
- play offline and enjoy short loadtimes
- sizable window with large imageframe
- create your own teases and play in fullscreen
- play a detailed tutorial and learn how it works
- download more optional teases at official thread
- support for html in instructiontext (including hyperlinks)
- support for images, video and audio as media
- support for random media selection with * (for example: id="girl*.jpg")
- combine a picture and a audio file on the same page
- use custom buttons and delays (hidden, secret, visible) for navigation
- randomize navigation target, delay length and metronome bpm
- add metronome and set the speed (bpm) for the metronome on the page
- hidden pages with delay seconds="0"
- optional start-with attribute for delay (e.g. start-with="120" but stop after 20 seconds)
- optional target attribute for audio and video to switch the page after media is played
- optional start-at/stop-at attributes for audio and video (e.g. stop-at="0:00:30")
- conditional manipulation with set/unset and if-set/if-not-set and custom flags
- use set/unset on button, delay or page
- use if-set/if-not-set on button, delay, page, metronome, audio, image or video
- supports multiple flags in set/unset (e.g. set="A,B")
- supports multiple flags in if-set/if-not-set: e.g. "A+B" (A AND B), "A|B" (A OR B)

**Features from TeaseMeV1 not supported in TeaseMeV2** 
- import milovana flashteases and htmlteases