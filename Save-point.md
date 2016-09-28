This redirects to the start
```javascript
   function pageCheck() {
      // If the current page != lastPage, redirect to "start"
   
      var vLastPage = scriptVars.get("vLastPage");
      if (vLastPage != "" && vLastPage != "start") {
         if (vLastPage == guideSettings.getCurrPage()) {
            overRide.setAudio("", "","","","","","","");
            overRide.setPage("start");
            return false;
         }
      }
      scriptVars.put("vLastPage", guideSettings.getCurrPage());
      return true;
   }
```


```javascript
      <Page id="Intro.3"> 
        <javascript>
         <![CDATA[
         function pageLoad() {
            if (!pageCheck()) {return false};
         }
         ]]>   
        </javascript>
        <Text></Text> 
        <Image id="images/4.jpg" />     
        <Button target="Intro.4">A</Button>
      </Page>
```