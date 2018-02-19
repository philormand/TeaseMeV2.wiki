### String getTitle()
  
Gets the Title of the Guide
  
#### Returns  
String containing the Guide Title
  
***
### String getAuthorName()
  
Gets the Author of the Guide
  
#### Returns  
String containing the Author's Name
  
***
### String getMediaDirectory()
  
Gets the media directory of the guide
  
#### Returns  
String containing the Media Directory
  
***
### String getCss()
  
Gets the custom CSS for the Guide
  
#### Returns  
String containing the Guide CSS
  
***
### String getGlobaljScript()
  
Gets the Global Java Script for the Guide
  
#### Returns  
String containing the Guide global Java Script
  
***
### String getPref(String key)
  
Gets a text guide preference
  
#### Parameters
String key : the name of the preference  
#### Returns  
String containing the value currently stored
  
***
### void setPref(String key, String value)
  
Sets an existing text guide preference
  
#### Parameters
String key : the name of the preference  
String value : the value to store in that preference  
  
***
### void addPref(String key, String value, String screenDesc, int sortOrder)
  
Adds a new text guide preference
  
#### Parameters
String key : the name of the preference  
String value : the default value  
String screenDesc : the text displayed on the screen in guide preferences  
int sortOrder :   
  
***
### Boolean isPref(String key)
  
Gets a true / false guide preference
  
#### Parameters
String key : the name of the preference  
#### Returns  
Boolean containing the value currently stored
  
***
### void setPref(String key, Boolean value)
  
Sets an existing true / false guide preference
  
#### Parameters
String key : the name of the preference  
Boolean value :   
#### Returns  
void containing the new value to store
  
***
### void addPref(String key, Boolean value, String screenDesc, int sortOrder)
  
Adds a new true / false guide preference
  
#### Parameters
String key : the name of the preference  
Boolean value : the default value  
String screenDesc : the text displayed on the screen in guide preferences  
int sortOrder :   
  
***
### Double getPrefNumber(String key)
  
Gets a numeric guide preference
  
#### Parameters
String key : the name of the preference  
#### Returns  
Double containing the value currently stored
  
***
### void setPref(String key, Double value)
  
Sets an existing numeric guide preference
  
#### Parameters
String key : the name of the preference  
Double value :   
#### Returns  
void containing the new value to store
  
***
### void addPref(String key, Double value, String screenDesc, int sortOrder)
  
Adds a new numeric guide preference
  
#### Parameters
String key : the name of the preference  
Double value : the default value  
String screenDesc : the text displayed on the screen in guide preferences  
int sortOrder :   
  
***
### String getFormField(String key)
  
Gets the value of an html form field from either the left or right pane
  
#### Parameters
String key : the value in the name attribute on the html input field in the form  
#### Returns  
String containing the value the user entered in the field
  
***
### String getCurrPage()
  
Gets the current page name
  
#### Returns  
String containing the name of the current page
  
***
### String getPrevPage()
  
Gets the previous page name
  
#### Returns  
String containing the name of the page you just came from
  
***
### boolean canShow(String IifSet, String IifNotSet)
  
Checks the current flags against a list of flags passed in
  
#### Parameters
String IifSet : Flags in this list must have been set in the tease  
String IifNotSet : Flags in this list must not be set  
#### Returns  
boolean containing true if the set and unset flags match the current flags
  
***
### void setFlags(String flagNames)
  
Sets a list of flags
  
#### Parameters
String flagNames : comma separated list of flags to set  
  
***
### void unsetFlags(String flagNames)
  
Clears a list of flags
  
#### Parameters
String flagNames : comma separated list of flags to clear  
  
***
### boolean isSet(String flagNames)
  
Checks if a list of flags is set
  
#### Parameters
String flagNames : List of flags to check  
#### Returns  
boolean containing true if all flags are set
  
***
### boolean isNotSet(String flagNames)
  
Checks if a list of flags is not set
  
#### Parameters
String flagNames : List of flags to check  
#### Returns  
boolean containing true if none of the flags is set
  
***
### long dateDifference(String type, Object jsdate1, Object jsdate2)
  
Amount of time between 2 dates
  
#### Parameters
String type : d,h,m or s to return days, hours, minutes or seconds  
Object jsdate1 : (JavaScript date object) Date one (normally the earlier date)  
Object jsdate2 : (JavaScript date object) Date two  
#### Returns  
long containing a whole number of the type chosen, between the two dates
  
***
### int getRandom(String random)
  
Gets a random number
  
#### Parameters
String random : (nn..nn) so for a number between 5 and 20 (5..20)  
#### Returns  
int containing random a whole number between the two values (inclusive of the two values)
  
***
### int getRandom(int intMin, int intMax)
  
Gets a random number
  
#### Parameters
int intMin :   
int intMax :   
#### Returns  
int containing random a whole number between the two values (inclusive of the two values)
  
***
### int getRandom(int intMax)
  
Gets a random number
  
#### Parameters
int intMax :   
#### Returns  
int containing random a whole number between one and the value passed in inclusive of the value passsed in
  
***
### int getMilisecFromTime(String iTime)
  
Gets the number of milliseconds after midnight for a time.
  
#### Parameters
String iTime : 00:00:00  (09:30:00 would give the number of milliseconds to 9:30am)  
#### Returns  
int containing a whole number of milliseconds
  
***
### String getVersion()
  
Gets the version of GuideMe the user is running
  
#### Returns  
String containing the version in the format n.n.n
  
***
### String listFiles(String FolderName)
  
Gets a comma separated list of files for a folder (directory)
  
#### Parameters
String FolderName : name of the folder to find files in  
#### Returns  
String containing a list of the files
  
***
### String listSubFolders(String FolderName)
  
Gets a comma separated list of sub folders for a folder
  
#### Parameters
String FolderName : name of the folder to find sub folders in  
#### Returns  
String containing a list of the folders
  
***
### String getRandomFile(String wildcard, String strSubDir)
  
Gets a random file
  
#### Parameters
String wildcard : a file pattern (a*.jpg will return a file starting with a and ending in .jpg)  
String strSubDir : sub folder to use if any  
#### Returns  
String containing the path and name of the file
  
***
### Boolean fileExists(String fileName)
  
Checks to see if a file exists
  
#### Parameters
String fileName : name of file to check for  
#### Returns  
Boolean containing true if the file exists
  
***
### Boolean directoryExists(String fileName)
  
Checks if a folder exists
  
#### Parameters
String fileName : folder to check for  
#### Returns  
Boolean containing true if the folder exists
  
***
### void setClockText(String lblLeft)
  
Sets the text where the clock is displayed
  
#### Parameters
String lblLeft : text to over write the clock with  
  
***
### void setTitleText(String lblCentre)
  
Sets the text where the title / author are displayed
  
#### Parameters
String lblCentre : text to over write the title  
  
***
### void setTimerText(String lblRight)
  
Sets the text where the timer is usually displayed
  
#### Parameters
String lblRight : text to over write the timer with  
  
***
### void setLeftHtml(String leftHtml)
  
Replaces the complete html in the left (Image) pane
  
#### Parameters
String leftHtml : html to over write the current html  
  
***
### void setLeftBody(String leftBody, String overRideStyle)
  
Replaces the body section within the html on the left (Image) pane
  
#### Parameters
String leftBody : html fragment to over write the current body contents  
String overRideStyle : CSS to style the html (will use the default if this is blank)  
  
***
### void clearImage()
  
Clears the image in the left pane
  
  
***
### void setRightHtml(String rightHtml)
  
Replaces the complete html in the right (text) pane
  
#### Parameters
String rightHtml :   
  
***
### void setRightBody(String brwsText, String overRideStyle)
  
Replaces the body section within the html on the right (text) pane
  
#### Parameters
String brwsText : html fragment to over write the current body contents  
String overRideStyle : CSS to style the html (will use the default if this is blank)  
  
***
### String jsReadFile(String path)
  
Reads the contents of a file into a string
  
#### Parameters
String path : the path to the file  
#### Returns  
String containing a string containing the contents of the file
  
***
### void jsWriteFile(String path, String contents)
  
Writes a string to a file
  
#### Parameters
String path : the path to the file  
String contents : a string containing the contents of the file  
  
***
### String[] jsReadFileArray(String fileName)
  
Reads the contents of a file into an array of strings
 each line will be read into a new element into the array
  
#### Parameters
String fileName : the path to the file  
#### Returns  
String[] containing a string array containing the lines from the file
  
***
### void jsWriteFileArray(String path, java.lang.String[] contents)
  
Reads the contents of a file into an array of strings
 each line will be read into a new element into the array
  
#### Parameters
String path :   
java.lang.String[] contents : a string array containing the lines for the file  
  
***
### void enableButton(String id)
  
Enables a button on the screen
  
#### Parameters
String id : the id set when the button was defined  
  
***
### void disableButton(String id)
  
Disables a button on the screen
  
#### Parameters
String id : the id set when the button was defined  
  
***
### void addTimer(String delay, String jScript, String imageId, String text, String set, String unSet, String id)
  
Adds a timer to change various aspects of the screen / run a javascript function
  
#### Parameters
String delay : a time in seconds before the timer triggers  
String jScript : a javascript function to run when the timer triggers  
String imageId : the filename of the image to change to when the timer triggers  
String text : the html text to set the right html pane to when the timer triggers  
String set : the flags to set when the timer triggers  
String unSet : the flags to clear when the timer triggers  
String id : the identifier (name) of the new timer to manipulate the timer later  
  
***
### void resetTimer(String id, String delay)
  
Resets the count on a timer
  
#### Parameters
String id : the id set when the timer was created  
String delay : the time in seconds (from now) before the timer triggers  
  
***
### void updateJConsole(String logText)
  
Writes to the java script console in the debug window
 
 This also gets called by the jscriptLog function which will write to the log and the console
  
#### Parameters
String logText : text to display in the debug window  
  
***
### void clearJConsole()
  
Clears the java script console in the debug window
  
  
***
### boolean pageExists(String page)
  
Checks to see if a page exists
  
#### Parameters
String page : the page id to check for  
#### Returns  
boolean containing true if the page exists
  
***
### String fixPath(String pathIn)
  
Corrects a path so it contains the correct directory separator
 
 \ for Windows
 / for Mac and Linux
  
#### Parameters
String pathIn : the path to be corrected  
#### Returns  
String containing the path with the correct separators
  
***
### void playAudio(String audio, String startAt, String stopAt, int loops, String target, String jscript, String scriptVar)
  
Play an audio file
 
 id :
   File must be in the media directory (or subdirectory)
 	 Wild cards can be used
 	 e.g. kate/home*.*  would select an audio file in the sub directory kate with a file name starting with home
 
 startAt :  to start 90 seconds in 00:01:30
 stopAt :  to stop at 95 seconds into the video 00:01:35
 scriptVar: set script variables e.g. audio=finished,stage=5
  
#### Parameters
String audio :   
String startAt : the start time for the audio hh:mm:ss  
String stopAt : the stop time for audio hh:mm:ss  
int loops :   
String target : the page to go to when the audio stops  
String jscript : the Java Script function to run when the audio stops  
String scriptVar : set script variables  
  
***
### void playAudio(String audio, String startAt, String stopAt, int loops, String target, String jscript, String scriptVar, int volume)
  
Play an audio file
 
 id :
   File must be in the media directory (or subdirectory)
 	 Wild cards can be used
 	 e.g. kate/home*.*  would select an audio file in the sub directory kate with a file name starting with home
 
 startAt :  to start 90 seconds in 00:01:30
 stopAt :  to stop at 95 seconds into the video 00:01:35
 scriptVar: set script variables e.g. audio=finished,stage=5
  
#### Parameters
String audio :   
String startAt : the start time for the audio hh:mm:ss  
String stopAt : the stop time for audio hh:mm:ss  
int loops :   
String target : the page to go to when the audio stops  
String jscript : the Java Script function to run when the audio stops  
String scriptVar : set script variables  
int volume : value between 0 and 100 to set the volume  
  
***
### String getDataDirectory()
  
Gets the absolute path to the current tease directory
  
