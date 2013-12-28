Adds a delay (= countdown) to a page. Only one active delay on a page is allowed.     

### mandatory attributes

**seconds** to set the length of a delay in seconds   
use _(min..max)_ to set a random delay length between  
use _0_ to set a hidden page with a zero length delay   
**target** page to go to when the delay reaches zero  
use _prefix(min..max)_ to go to a random page   
```
<Delay seconds="0" target="page(2..10)" />	  
```

### optional attributes

**style** of Delay: _normal_ (default), _secret_ (question marks) or _hidden_ (invisible)  
**start-with** starts the delay with a specific number of seconds without changing the length  
**onTriggered** javascript function to run when delay reaches zero  
```
<Delay seconds="(5..10)" target="page2" style="normal" start-with="50" onTriggered="advanceTask()" />
```
**set** or **unset** flags (multiple flags seperated with ,)  
**if-set** button is only shown if the flags listed have been set   
**if-not-set** button is only shown if the flags listed have not been set  
_"flag1+flag2"_ (flag1 AND flag2), _"flag1|flag2"_ (flag1 OR flag2)   


```
<Delay seconds="(5..25)" target="page2" set="flag1,flag2" unset="flag3", if-set="flag4+flag5" if-not-set="flag6" />
```

### add a delay using javascript

_overRide.setDelay(String target, String delay, String startWith, String style, String set, String unSet, String jScript)_

```
<javascript>
   <![CDATA[
      function pageLoad() {
         overRide.setDelay("page2", "10", "20", "hidden", "", "", "advanceTask()");
      }
      function advanceTask() {
      }
   ]]>
</javascript>
```