Adds a button on a page. Multiple buttons  on a single page are allowed.     

### Mandatory Attributes

**target** page to go to when the button is clicked   
use _prefix(min..max)_ to go to a random page  
```
<Button target="page(2..10)">Continue</Button>
```

### Optional Attributes

**style** of delay: _normal_ (default), _secret_ (question marks) or _hidden_ (invisible)  
**set** or **unset** flags (multiple flags seperated with ,)  
**if-set** button is only shown if the flags listed have been set   
**if-not-set** button is only shown if the flags listed have not been set  
_"flag1+flag2"_ (flag1 AND flag2), _"flag1|flag2"_ (flag1 OR flag2)   
**onTriggered** javascript function to run when button is clicked  

```
<Delay target="Saved" onclick="save()" set="flag1,flag2" unset="flag3", if-set="flag4+flag5" if-not-set="flag6">Save</Button>
```