Use javascript on a page
```
<javascript>
   <![CDATA[
      function pageLoad() {
         // save a variable
         scriptVars.put("Name", "Content");
         // load a variable
         var tmp = scriptVars.get("Variable");      
      }
   ]]>
</javascript>
```