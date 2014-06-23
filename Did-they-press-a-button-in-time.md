```xml
 
   <Page id="Page1">
      <Button target="mercy">Mercy</Button>
      <javascript>
        <![CDATA[
        function pageLoad() {
            //Set current date plus 30 seconds
            var delayEnd = new Date(new Date().getTime() + 30000)
            //put the value in scriptvars
            scriptVars.put("delayEnd",delayEnd);
        }
        ]]>
      </javascript>
    </Page>
   
    <Page id="mercy">
      <Text>
        So did you press it correctly?
      </Text>
      <javascript>
        <![CDATA[
        function pageLoad() {
            //get current time
            var timeNow = new Date();
            //get the end time
            var delayEnd = scriptVars.get("delayEnd");
            //mercy not allowed in the last 5 seconds so get the time 5 seconds before the end
            var delayFailStart = new Date(delayEnd.getTime() - 5000);
            //display a button based on whether they asked for mercy in the last 5 seconds
            if (timeNow < delayEnd && timeNow > delayFailStart) {
                overRide.addButton("delayFail","Delay Punishment","","","","");
            } else {
                overRide.addButton("delayPass","Delay Reward","","","","");
            }
        }
        ]]>
      </javascript>
    </Page>
 
```