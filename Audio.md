Play an audio file  
**id**  path to the audio file this is relative to the media directory for the tease.  
Sub-directories can be used.  
Wildcard character * can be used  
multiple image nodes are allowed per page, the first valid one is used  
sub1/kate*.mp3  would choose one mp3 file that started with kate in the sub-directory sub1 in the teases media directory  
**if-set** will only play if the flags listed have been set   
**if-not-set** will only play if the flags listed have not been set   
**"flag1+flag2"** (flag1 AND flag2), **"flag1|flag2"** (flag1 OR flag2)    
**start-at** time within the file to start at (hh:mm:ss)  
**stop-at** time within the file to stop at (hh:mm:ss)  
**target** page to go to when the audio finishes  
**loops** number of times to repeat the audio  
**onTriggered** javascript function to run when the audio finishes  

```
      <Audio id="music.mp3" start-at="00:01:48" stop-at="00:02:11" onTriggered="audioP2()" target="Page3" loops="1" if-set="flag1+flag2" if-not-set="flag3" />
```