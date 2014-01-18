## This is where you can store data between pages / scripts  
Currently variables have to be stored as strings and converted back from strings when retrieved.  
(This is so they can be displayed correctly when using <span>variable name</span> when text is displayed)

var pl1Count = Number(scriptVars.get("pl1Count"));  
pl1Count = pl1Count + 1;  
scriptVars.put("pl1Count", pl1Count.toString());  

