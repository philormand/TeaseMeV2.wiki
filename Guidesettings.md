## Guide Preferences
This allows you to store guide preferences.  
ScriptVars get deleted if you do a restart from the menu.  
Guide settings do not they remain in place if the tease is restarted  
  
Guide settings can also be a number or true / false (boolean) rather than just strings.  
  
### String Values  
guideSettings.getPref(String key)  
guideSettings.setPref(String key, String value)  
  
### Boolean Values  
guideSettings.isPref(String key)  
guideSettings.setPref(String key, Boolean value)  

### Numeric Values  
guideSettings.getPrefNumber(String key)  
guideSettings.setPref(String key, Double value)  

### Values entered via an html form in the right pane  
key is the name given the the html input tag, it will return the value the user entered.  
guideSettings.getFormField(String key)  

### Current Page
Gets the page the script is being run for  
guideSettings.getCurrPage();  

### Previous Page
Gets the page we were on before this one  
guideSettings.getPrevPage();  