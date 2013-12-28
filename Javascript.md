Use javascript on a page
```
<javascript>
   <![CDATA[
      function pageLoad() {
         // save a variable as string
         scriptVars.put("name", "value");
         // load a variable as string 
         var tmp1 = scriptVars.get("name");
         // load a variable as integer
         var tmp2 = parseInt(scriptVars.get("name"));
      }
   ]]>
</javascript>
```