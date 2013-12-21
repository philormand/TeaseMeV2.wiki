Play a video file  
**id**  path to the video file this is relative to the media directory for the tease.  
Sub-directories can be used.  
Wildcard character * can be used  
multiple image nodes are allowed per page, the first valid one is used  
sub1/kate*.mp4  would choose one mp4 file that started with kate in the sub-directory sub1 in the teases media directory  
**if-set** will only play if the flags listed have been set   
**if-not-set** will only play if the flags listed have not been set  
**start-at** time within the file to start at (hh:mm:ss)  
**stop-at** time within the file to stop at (hh:mm:ss)  
**target** page to go to when the video finishes  
**loops** number of times to repeat the video  
**onTriggered** javascript function to run when the video finishes  

```
      <Video id="video.flv" start-at="00:01:00" stop-at="00:01:30" onTriggered="videoP6()" target="Page7" loops="1" if-set="page1" if-not-set="page2"/>
```