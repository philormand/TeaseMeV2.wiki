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