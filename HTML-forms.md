```xml
    <Page id="start">
      <Text>
        <div>
          <div>
            <div>Hello <span>myName</span> how are you today. Are you really <span>myage</span>?</div>
            <div>I can't believe your hand is only <span>size</span> inches long, that is tiny</div>
            <form>
              <input checked="" type="radio" value="male" name="sex" />Male<br /><input type="radio" value="female" name="sex" />Female<br /><input type="checkbox" name="vehicle1" />I have a bike<br /><input checked="" type="checkbox" name="vehicle2" />I have a car <br />Please enter some text: <input value="this should be text" name="text1" /><br />Who are the worst drivers? <select name="driver"><option value="BMW" />BMW<option value="Audi" />Audi<option selected="" value="Mercedes" />Mercedes<option value="Volvo" />Volvo</select></form>
          </div>
        </div>
      </Text>
      <javascript><![CDATA[
		function button1clicked() {
			var sex = guideSettings.getFormField("sex");
			var vehicle1 = guideSettings.getFormField("vehicle1");
			var vehicle2 = guideSettings.getFormField("vehicle2");
			var text1 = guideSettings.getFormField("text1");
			var driver = guideSettings.getFormField("driver");
			jscriptLog("start button1 sex " + sex);
			jscriptLog("start button1 vehicle1 " + vehicle1);
			jscriptLog("start button1 vehicle2 " + vehicle2);
			jscriptLog("start button1 text1 " + text1);
			scriptVars.put("sex", sex);
			scriptVars.put("vehicle1", vehicle1);
			scriptVars.put("vehicle2", vehicle2);
			scriptVars.put("text1", text1);
			scriptVars.put("driver", driver);
		}
		]]></javascript>
      <Button target="Page1a" image="button.png"  onclick="button1clicked()" />
    </Page>
 
```