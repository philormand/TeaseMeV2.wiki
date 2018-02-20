<table><tr><td><h1>Tease</h1>
<h2>Attributes</h2>
<table><tr><th>Name</th><th>Type</th><th>Use</th><th>Comment</th></tr>
<tr><td>id</td><td>string</td><td>optional</td><td>Used for backward compatibility with TeaseMe</td></tr>
<tr><td>scriptVersion</td><td>string</td><td>optional</td><td>Used for backward compatibility with TeaseMe</td></tr>
</table>
<table><tr><td><h1>Title</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>1</td><td>1</td><td>Title for the Guide</td></tr></table>
</td></tr></table>
<table><tr><td><h1>Url</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>1</td><td>Url for any Guide specific information</td></tr></table>
</td></tr></table>
<table><tr><td><h1>Author</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>1</td><td>1</td><td>Information about the Author</td></tr></table>
<h2>Attributes</h2>
<table><tr><th>Name</th><th>Type</th><th>Use</th><th>Comment</th></tr>
<tr><td>id</td><td>string</td><td>optional</td><td>Used for backward compatibility with TeaseMe</td></tr>
</table>
<table><tr><td><h1>Name</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>1</td><td>1</td><td>Author's Name</td></tr></table>
</td></tr></table>
<table><tr><td><h1>Url</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>1</td><td>Url for any Author information</td></tr></table>
</td></tr></table>
</td></tr></table>
<table><tr><td><h1>MediaDirectory</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>1</td><td>1</td><td>Folder to store Pictures, sounds and video. This is relative to where the Guide xml is stored</td></tr></table>
</td></tr></table>
<table><tr><td><h1>Settings</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>1</td><td>true / false settings for the guide</td></tr></table>
<table><tr><td><h1>AutoSetPageWhenSeen</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>1</td><td>Whether to add the page name as a flag to the list of set flags when the page is viewed</td></tr></table>
</td></tr></table>
<table><tr><td><h1>PageSound</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>1</td><td>Whether to play the page change sound when the page changes</td></tr></table>
</td></tr></table>
<table><tr><td><h1>ForceStartPage</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>1</td><td>Whether to force the guide to start on the start page every time it is loaded</td></tr></table>
</td></tr></table>
</td></tr></table>
<table><tr><td><h1>pref</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>unbounded</td><td>Guide Preferences.  These will show on the guide preference screen and can be used in Java Script, Text displayed in the HTML windows or on buttons</td></tr></table>
<h2>Attributes</h2>
<table><tr><th>Name</th><th>Type</th><th>Use</th><th>Comment</th></tr>
<tr><td>key</td><td>string</td><td>required</td><td>The variable name that you can reference in java script or in text / buttons</td></tr>
<tr><td>type</td><td></td><td>required</td><td>whether the value should be Boolean (true/false), String (any text) or a Number (Valid values are String, Boolean, Number)</td></tr>
<tr><td>sortOrder</td><td>string</td><td>required</td><td>allows you to define the order it will appear on the guide preference screen</td></tr>
<tr><td>screen</td><td>string</td><td>required</td><td>The text to display on the preference screen next to the input field</td></tr>
<tr><td>value</td><td>string</td><td>required</td><td>the default value to use if the user has not set a value yet</td></tr>
</table>
</td></tr></table>
<table><tr><td><h1>GlobalJavascript</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>1</td><td>Java Script that is available in all pages.  This will be a series of java script functions that can be called from any other java script function.  The java script must be within a CDATA section (or be properly "escaped")</td></tr></table>
</td></tr></table>
<table><tr><td><h1>CSS</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>1</td><td>CSS to over ride the default CSS used by Guide me.  Any CSS included here can be used on any page.</td></tr></table>
</td></tr></table>
<table><tr><td><h1>Pages</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>1</td><td>1</td><td>Wraps all the individual pages</td></tr></table>
<table><tr><td><h1>Include</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>unbounded</td><td>This allows you to break your pages into multiple xml files and include them in a "parent" xml file</td></tr></table>
<h2>Attributes</h2>
<table><tr><th>Name</th><th>Type</th><th>Use</th><th>Comment</th></tr>
<tr><td>file</td><td>string</td><td>required</td><td>name of the xml file (must be in the media directory) that needs to be included</td></tr>
</table>
</td></tr></table>
<table><tr><td><h1>Page</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>1</td><td>unbounded</td><td>This contains the information for a page</td></tr></table>
<h2>Attributes</h2>
<table><tr><th>Name</th><th>Type</th><th>Use</th><th>Comment</th></tr>
<tr><td>id</td><td>string</td><td>required</td><td>The name of the page this is used in "target" to identify this page as the target page</td></tr>
<tr><td>if-set</td><td>string</td><td>optional</td><td>List of flags that must be set for this page to be displayed</td></tr>
<tr><td>if-not-set</td><td>string</td><td>optional</td><td>List of flags that must not be set for this page to be displayed</td></tr>
<tr><td>set</td><td>string</td><td>optional</td><td>List of flags to set when this page is displayed</td></tr>
<tr><td>unset</td><td>string</td><td>optional</td><td>List of flags to clear when this page is displayed</td></tr>
<tr><td>if-before</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the page will only be displayed before this time</td></tr>
<tr><td>if-after</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the page will only be displayed after this time</td></tr>
</table>
<table><tr><td><h1>Audio</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>unbounded</td><td>Play an audio file (if there is more than one Audio node it will play the first "valid" one)</td></tr></table>
<h2>Attributes</h2>
<table><tr><th>Name</th><th>Type</th><th>Use</th><th>Comment</th></tr>
<tr><td>id</td><td>string</td><td>required</td><td>Name of the audio file (it must be in the media directory) </td></tr>
<tr><td>target</td><td>string</td><td>optional</td><td>Name of the page to go to when the audio finishes</td></tr>
<tr><td>start-at</td><td>time</td><td>optional</td><td>Elapsed time within the audio file to start playing (hh:mm:ss)</td></tr>
<tr><td>stop-at</td><td>time</td><td>optional</td><td>Elapsed time within the audio file to stop playing (hh:mm:ss)</td></tr>
<tr><td>if-set</td><td>string</td><td>optional</td><td>List of flags that must be set for this audio to be played</td></tr>
<tr><td>if-not-set</td><td>string</td><td>optional</td><td>List of flags that must not be set for this audio to be played</td></tr>
<tr><td>loops</td><td>integer</td><td>optional</td><td>Number of times to loop the audio</td></tr>
<tr><td>onTriggered</td><td>string</td><td>optional</td><td>Java Script function to call when the audio finishes</td></tr>
<tr><td>if-before</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the audio will only be played before this time</td></tr>
<tr><td>if-after</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the audio will only be played after this time</td></tr>
<tr><td>scriptvar</td><td>string</td><td>optional</td><td>Comma separated list to set script variables e.g.svar1=fred,svar2=5</td></tr>
<tr><td>volume</td><td>string</td><td>optional</td><td>0 to 100 % of normal volume</td></tr>
</table>
</td></tr></table>
<table><tr><td><h1>Button</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>unbounded</td><td>A button to display on the screen.  Text within the node will display as the button text</td></tr></table>
<h2>Attributes</h2>
<table><tr><th>Name</th><th>Type</th><th>Use</th><th>Comment</th></tr>
<tr><td>target</td><td>string</td><td>required</td><td>Name of the page to go to when the button is clicked</td></tr>
<tr><td>set</td><td>string</td><td>optional</td><td>list of flags to set if the button is clicked</td></tr>
<tr><td>unset</td><td>string</td><td>optional</td><td>list of flags to clear if the button is clicked</td></tr>
<tr><td>if-set</td><td>string</td><td>optional</td><td>List of flags that must be set for this button to display</td></tr>
<tr><td>if-not-set</td><td>string</td><td>optional</td><td>List of flags that must not be set for this button to display</td></tr>
<tr><td>if-before</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the button will only be displayed before this time</td></tr>
<tr><td>if-after</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the button will only be displayed after this time</td></tr>
<tr><td>onclick</td><td>string</td><td>optional</td><td>Java Script function to call when the button is clicked</td></tr>
<tr><td>image</td><td>string</td><td>optional</td><td>image to display on the button</td></tr>
<tr><td>hotkey</td><td>string</td><td>optional</td><td>key on keyboard to press to click the button</td></tr>
<tr><td>scriptvar</td><td>string</td><td>optional</td><td>comma separated list to set script variables e.g.svar1=fred,svar2=5</td></tr>
<tr><td>fontName</td><td>string</td><td>optional</td><td>font name to use for the text</td></tr>
<tr><td>fontHeight</td><td>integer</td><td>optional</td><td>size of the text</td></tr>
<tr><td>bgColor1</td><td>string</td><td>optional</td><td>background color</td></tr>
<tr><td>bgColor2</td><td>string</td><td>optional</td><td>second background color for a graduated fill</td></tr>
<tr><td>fontColor</td><td>string</td><td>optional</td><td>color of the text</td></tr>
<tr><td>sortOrder</td><td>string</td><td>optional</td><td>sort value to enable the buttons to be sorted</td></tr>
<tr><td>disabled</td><td>boolean</td><td>optional</td><td>true to disable a button when the page is loaded</td></tr>
<tr><td>id</td><td>string</td><td>optional</td><td>id of the button used to enable and disable it from javascript</td></tr>
</table>
</td></tr></table>
<table><tr><td><h1>Delay</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>unbounded</td><td>A delay which results in an action after a number of seconds</td></tr></table>
<h2>Attributes</h2>
<table><tr><th>Name</th><th>Type</th><th>Use</th><th>Comment</th></tr>
<tr><td>target</td><td>string</td><td>required</td><td>Name of the page to go to when the delay reaches zero</td></tr>
<tr><td>start-with</td><td>integer</td><td>optional</td><td>seconds to start with (will allow you to display more time than there actually is)</td></tr>
<tr><td>style</td><td></td><td>required</td><td>normal displays the time left.  hidden displays ??:?? to indicate a delay but not how much time is left.  secret displays nothing so the user does not know there is a delay</td></tr>
<tr><td>seconds</td><td>integer</td><td>required</td><td>Number of seconds for the delay</td></tr>
<tr><td>if-set</td><td>string</td><td>optional</td><td>List of flags that must be set to use the delay</td></tr>
<tr><td>if-not-set</td><td>string</td><td>optional</td><td>List of flags that must not be set to use the delay</td></tr>
<tr><td>if-before</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the delay will only be used before this time</td></tr>
<tr><td>if-after</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the delay will only be used after this time</td></tr>
<tr><td>set</td><td>string</td><td>optional</td><td>list of flags to set if the delay reaches zero</td></tr>
<tr><td>unset</td><td>string</td><td>optional</td><td>list of flags to clear if the delay reaches zero</td></tr>
<tr><td>scriptvar</td><td>string</td><td>optional</td><td>comma separated list to set script variables if the delay reaches zero e.g.svar1=fred,svar2=5</td></tr>
<tr><td>onTriggered</td><td>string</td><td>optional</td><td>Java Script function to call if the delay reaches zero</td></tr>
</table>
</td></tr></table>
<table><tr><td><h1>LoadGuide</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>unbounded</td><td>Allows a different Guide to be loaded.
You can specify a page to start at and the page in this guide to return to (when the guide is loaded next)
You can run javascript in this page before you leave and also in the guide you are going to before it loads the target page.						
						</td></tr></table>
<h2>Attributes</h2>
<table><tr><th>Name</th><th>Type</th><th>Use</th><th>Comment</th></tr>
<tr><td>guidePath</td><td>string</td><td>required</td><td>Filename of the guide to load</td></tr>
<tr><td>target</td><td>string</td><td>required</td><td>Page to load in the new guide</td></tr>
<tr><td>return-target</td><td>string</td><td>required</td><td>Page to load in this Guide when you next load this guide</td></tr>
<tr><td>if-set</td><td>string</td><td>optional</td><td>List of flags that must be set to load the new guide</td></tr>
<tr><td>if-not-set</td><td>string</td><td>optional</td><td>List of flags that must not be set to load the new guide</td></tr>
<tr><td>if-before</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the guide will only be loaded before this time</td></tr>
<tr><td>if-after</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the guide will only be loaded after this time</td></tr>
<tr><td>preScript</td><td>string</td><td>optional</td><td>Java Script function to call in this guide before leaving</td></tr>
<tr><td>postScript</td><td>string</td><td>optional</td><td>Java Script function to call in the new guide</td></tr>
</table>
</td></tr></table>
<table><tr><td><h1>Timer</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>unbounded</td><td>A timer which results in an action after a number of seconds (similar to a delay but designed to update the current page not go to a new one).  Text within the node will display in the right text pane</td></tr></table>
<h2>Attributes</h2>
<table><tr><th>Name</th><th>Type</th><th>Use</th><th>Comment</th></tr>
<tr><td>seconds</td><td>integer</td><td>required</td><td>Number of seconds for the timer</td></tr>
<tr><td>if-set</td><td>string</td><td>optional</td><td>List of flags that must be set to use the timer</td></tr>
<tr><td>if-not-set</td><td>string</td><td>optional</td><td>List of flags that must not be set to use the timer</td></tr>
<tr><td>if-before</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the timer will only be used before this time</td></tr>
<tr><td>if-after</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the timer will only be used after this time</td></tr>
<tr><td>set</td><td>string</td><td>optional</td><td>list of flags to set if the timer reaches zero</td></tr>
<tr><td>unset</td><td>string</td><td>optional</td><td>list of flags to clear if the timer reaches zero</td></tr>
<tr><td>imageId</td><td>string</td><td>optional</td><td>Image to change to when the timer reaches zero</td></tr>
<tr><td>id</td><td>string</td><td>optional</td><td>Timer name to use to re run he timer</td></tr>
<tr><td>onTriggered</td><td>string</td><td>optional</td><td>Java Script function to call when the timer reaches zero</td></tr>
</table>
</td></tr></table>
<table><tr><td><h1>Image</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>unbounded</td><td>Image to display in the left pane</td></tr></table>
<h2>Attributes</h2>
<table><tr><th>Name</th><th>Type</th><th>Use</th><th>Comment</th></tr>
<tr><td>id</td><td>string</td><td>required</td><td>Image name / path</td></tr>
<tr><td>if-set</td><td>string</td><td>optional</td><td>List of flags that must be set to use the image</td></tr>
<tr><td>if-not-set</td><td>string</td><td>optional</td><td>List of flags that must not be set to use the image</td></tr>
<tr><td>if-before</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the image will only be used before this time</td></tr>
<tr><td>if-after</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the image will only be used after this time</td></tr>
</table>
</td></tr></table>
<table><tr><td><h1>Metronome</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>unbounded</td><td>Play a Metronome sound</td></tr></table>
<h2>Attributes</h2>
<table><tr><th>Name</th><th>Type</th><th>Use</th><th>Comment</th></tr>
<tr><td>bpm</td><td>integer</td><td>required</td><td>beats per minute</td></tr>
<tr><td>if-set</td><td>string</td><td>optional</td><td>List of flags that must be set to use the metronome</td></tr>
<tr><td>if-not-set</td><td>string</td><td>optional</td><td>List of flags that must not be set to use the metronome</td></tr>
<tr><td>if-before</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the metronome will only be used before this time</td></tr>
<tr><td>if-after</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the metronome will only be used after this time</td></tr>
<tr><td>beats</td><td>integer</td><td>optional</td><td>4 (unless you want to do more advanced stuff)</td></tr>
<tr><td>loops</td><td>integer</td><td>optional</td><td>0 (unless you want to do more advanced stuff)</td></tr>
<tr><td>rhythm</td><td>string</td><td>optional</td><td>blank (unless you want to do more advanced stuff)</td></tr>
</table>
</td></tr></table>
<table><tr><td><h1>Text</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>1</td><td>Text to display in the right pane</td></tr></table>
</td></tr></table>
<table><tr><td><h1>LeftText</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>1</td><td>Text to display in the left pane (instead of an image or video)</td></tr></table>
</td></tr></table>
<table><tr><td><h1>Video</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>unbounded</td><td>Play an video file (if there is more than one Video node it will play the first "valid" one)</td></tr></table>
<h2>Attributes</h2>
<table><tr><th>Name</th><th>Type</th><th>Use</th><th>Comment</th></tr>
<tr><td>id</td><td>string</td><td>required</td><td>name of the video file (it must be in the media directory) </td></tr>
<tr><td>target</td><td>string</td><td>optional</td><td>Name of the page to go to when the video finishes</td></tr>
<tr><td>start-at</td><td>time</td><td>optional</td><td>Elapsed time within the video file to start playing (hh:mm:ss)</td></tr>
<tr><td>stop-at</td><td>time</td><td>optional</td><td>Elapsed time within the audio file to stop playing (hh:mm:ss)</td></tr>
<tr><td>if-set</td><td>string</td><td>optional</td><td>List of flags that must be set for this video to be played</td></tr>
<tr><td>if-not-set</td><td>string</td><td>optional</td><td>List of flags that must not be set for this video to be played</td></tr>
<tr><td>if-before</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the video will only be played before this time</td></tr>
<tr><td>if-after</td><td>string</td><td>optional</td><td>Time of day (hh:mm) the video will only be played after this time</td></tr>
<tr><td>scriptvar</td><td>string</td><td>optional</td>|
<tr><td>loops</td><td>integer</td><td>optional</td><td>Number of times to loop the video</td></tr>
<tr><td>onTriggered</td><td>string</td><td>optional</td><td>Java Script function to call when the video finishes</td></tr>
<tr><td>scriptvar</td><td>string</td><td>optional</td><td>comma separated list to set script variables e.g.svar1=fred,svar2=5</td></tr>
</table>
</td></tr></table>
<table><tr><td><h1>javascript</h1>
<table><tr><th>Min</th><th>Max</th><th>Comment</th></tr>
<tr><td>0</td><td>1</td><td>JavaScript Functions for the page.  The java script must be within a CDATA section (or be properly "escaped")</td></tr></table>
</td></tr></table>
</td></tr></table>
</td></tr></table>
</td></tr></table>
