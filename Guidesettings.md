## Guide Preferences
This allows you to store guide preferences.  
ScriptVars get deleted if you do a restart from the menu.  
Guide settings remain in place if the tease is restarted  
You create a guide setting either using a [pref](/philormand/TeaseMeV2/wiki/Pref) node in the xml or using **addPref** in javascript
  
Guide settings can also be a number or true / false (boolean) rather than just strings.  
  
### String Values  
guideSettings.getPref(String key)  
guideSettings.setPref(String key, String value)  
guideSettings.addPref(String key, String value, String screenDesc, int sortOrder)  
  
### Boolean Values  
guideSettings.isPref(String key)  
guideSettings.setPref(String key, Boolean value)  
guideSettings.addPref(String key, Boolean value, String screenDesc, int sortOrder)   
```javascript
//will work as it tests the value of the object returned
if (userSettings.isPref("gay") == true )
//will not work as it only tests to see if an object is returned not that it is true
if (userSettings.isPref("gay"))
```
  
### Numeric Values  
guideSettings.getPrefNumber(String key)  
guideSettings.setPref(String key, Double value)  
guideSettings.addPref(String key, Double value, String screenDesc, int sortOrder)  
  
### Values entered via an html form in the right pane  
key is the name given the the html input tag, it will return the value the user entered.  
guideSettings.getFormField(String key)  
  
### Current Page
Gets the page the script is being run for  
guideSettings.getCurrPage();  
  
### Previous Page
Gets the page we were on before this one  
guideSettings.getPrevPage();  