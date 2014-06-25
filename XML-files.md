From version 0.1.2 you can access and process xml files that are in the media directory

So if we create a models.xml file
```xml
<models>
	<model>
	  <name>Sophia</name>
	  <category>sissy</category>
	  <difficulty>1</difficulty>
	  <tagline>Sophia tagline</tagline>
	  <description>Sophia description</description>
	  <haircolor>Brunette</haircolor>
	  <ethnicity>English</ethnicity>
	  <height>5' 4"</height>
	  <measures>34 30 33</measures>
	  <url>Sophia url</url>
	</model>
	<model>
	  <name>Emily</name>
	  <category>denial</category>
	  <difficulty>2</difficulty>
	  <tagline>Frustrater</tagline>
	  <description>Emily description</description>
	  <haircolor>Black</haircolor>
	  <ethnicity>Asian</ethnicity>
	  <height>5' 2"</height>
	  <measures>20 18 20</measures>
	  <url>Emily url</url>
	</model>
	<model>
	  <name>Hilda</name>
	  <category>pain</category>
	  <difficulty>3</difficulty>
	  <tagline>Hilda tagline</tagline>
	  <description>Hilda description</description>
	  <haircolor>Blonde</haircolor>
	  <ethnicity>Germanic</ethnicity>
	  <height>6'</height>
	  <measures>48 33 35</measures>
	  <url>Hilda url</url>
	</model>
	<model>
	  <name>Kate</name>
	  <category>humiliation</category>
	  <difficulty>4</difficulty>
	  <tagline>Kate tagline</tagline>
	  <description>Kate description</description>
	  <haircolor>Red</haircolor>
	  <ethnicity>Irish</ethnicity>
	  <height>4' 9"</height>
	  <measures>24 20 24</measures>
	  <url>Kate url</url>
	</model>
</models>
```
We can access it using standard dot notation
The following writes out the name category and hair colour of each model to the javascript log
```javascript
var modelsxml;  
modelsxml = comonFunctions.jsReadFile("models.xml");  
var modelsxmlobj = new XML(modelsxml);  
var modelobj;  
for (var i = 0; i < modelsxmlobj.model.length(); i++) {  
	 modelobj = modelsxmlobj.model[i];  
	 jscriptLog(modelobj.name);  
	 jscriptLog(modelobj.category);  
	 jscriptLog(modelobj.haircolor);  
}  
```
