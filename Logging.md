Java Script has it's own log file in the logging directory (jscript.log)  
The logging as standard implements rolling logs with a fixed size so once the disk space used exceeds a certain amount it will delete older logging.  
  
## Standard Logging  
For every time a script / function is run there is some standard logging  
The chapter of the guide (chapters are not yet fully implemented)  
The Page the script came from  
The function being run  
Whether this is a page load function.  
The javascript containing the function.  
The values contained in scriptVars and the flags passed into the script.  
The logs will look something like this  
   
2014-01-18 14:42:57,969 INFO  Jscript - Chapter: default  
2014-01-18 14:42:57,983 INFO  Jscript - Page: start  
2014-01-18 14:42:57,984 INFO  Jscript - javaFunction: pageLoad  
2014-01-18 14:42:57,984 INFO  Jscript - pageloading: true  
2014-01-18 14:42:57,984 INFO  Jscript - javaScriptText:   
		function pageLoad() {  
			.....  
		}  
		function savePref() {  
			.....  
		}  
		
		
2014-01-18 14:42:58,111 INFO  Jscript - Starting ScriptVariables: {sex=male, text1=this should be text, driver=Mercedes, vehicle1=false, vehicle2=true}  
2014-01-18 14:42:58,111 INFO  Jscript - Starting Flags {[start, Page1a]}  
  
  
When the script has finished the values contained in scriptVars and the flags are logged again (including any changes made by the script)  

2014-01-18 14:42:58,205 INFO  Jscript - Ending ScriptVariables: {sex=male, text1=this should be text, driver=BMW, vehicle1=false, vehicle2=true}  
2014-01-18 14:42:58,206 INFO  Jscript - Ending Flags {[start, Page1a]}  

## Errors
If your script causes an error it will be logged  
2014-01-18 12:53:55,778 ERROR Jscript - JavaScriptError line 4 column 39 Source 			overRide.leftHtml = '<!DOCTYPE html> error unterminated string literal (script#4)  

## Adding your own logging
You can write to the log file using the jscriptLog function from you own javascript  
This is mainly used for debugging.  
So  
jscriptLog("Can show ? " + comonFunctions.canShow(guide.getFlags(), "start", "fluffy"));  
Would write the following to the log  
2014-01-18 12:06:28,564 INFO  Jscript - Can show ? false  