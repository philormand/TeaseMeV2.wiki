Allows access to change the contents of the page.  
Most of these are identical to what is specified in the xml nodes.

## Button
overRide.addButton(String target, String text, String set, String unSet, String jScript, String image)  
  
## Delay
overRide.setDelay(String target, String delay, String startWith, String style, String set, String unSet, String jScript)  
  
## Video
overRide.setVideo(String id, String startAt, String stopAt, String target, String set, String unSet, String repeat, String jscript)  
  
## Audio
overRide.setAudio(String id, String startAt, String stopAt, String target, String set, String unSet, String repeat, String jscript)  
  
## Metronome
overRide.setMetronome(String bpm, int resolution, int loops, String rhythm)  
  
## Text on the right
overRide.setHtml(String html)  
  
## Image
overRide.setImage(String id)  
  
## Page Displayed Next
overRide.setPage(String page)  
When the next page is displayed if this is set it will go to this page rather than the one it would have.

## CSS for the text on the right
overRide.rightCss(String CSS)  
  
## Left pane
overRide.leftHtml(String html)  
The image pane on the left can be replaced with html.
Note this must be a complete html page unlike the right pane where you only need to provide the html for the body section of the html page.  
