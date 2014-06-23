## This is where you can store data between pages / scripts  

```javascript
            var myarray = [
                "alpha",
                "beta",
                "delta",
                "gamma"
            ];
            scriptVars.put("c_array",myarray);
			
			var varString = "Volvo XC60";
            scriptVars.put("varString",varString);

			var varFloat = 34.00; 
            scriptVars.put("varFloat",varFloat);

			var varInt = 34; 
            scriptVars.put("varInt",varInt);

			var varOct = 034; 
            scriptVars.put("varOct",varOct);

			var varHex = 0x34; 
            scriptVars.put("varHex",varHex);

			var varTrue = true;
            scriptVars.put("varTrue",varTrue);

			var varFalse = false;
            scriptVars.put("varFalse",varFalse);

			var varArray = ["Saab", "Volvo", "BMW"];
            scriptVars.put("varArray",varArray);

			var varObject = {firstName:"John", lastName:"Doe", age:50, eyeColor:"blue"};
            scriptVars.put("varObject",varObject);

			var varUndefined;
            scriptVars.put("varUndefined",varUndefined);

			var varNull = null;
            scriptVars.put("varNull",varNull);

			var varDate = new Date();            
            scriptVars.put("varDate",varDate);
			
			var booleanChecks = ["str1", "str2", "str3"];
			scriptVars.put("vbooleanChecks", booleanChecks);
```

