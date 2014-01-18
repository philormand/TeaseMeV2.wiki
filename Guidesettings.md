## Guide Preferences
This allows you to store guide preferences.  
ScriptVars get deleted if you do a restart from the menu.  
Guide settings do not they remain in place if the tease is restarted  
  
Guide settings can also be a number or true / false (boolean) rather than just strings.  
  
String Values  
guideSettings.getPref(String key)  
guideSettings.setPref(String key, String value)  
  
Boolean Values  
guideSettings.isPref(String key)  
guideSettings.setPref(String key, Boolean value)  

Numeric Values  
guideSettings.getPrefNumber(String key)  
guideSettings.setPref(String key, Double value)  

guideSettings.getFormField(String key)