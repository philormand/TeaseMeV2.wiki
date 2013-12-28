Adds a button on a page. Multiple buttons are allowed on a page.   

### Mandatory Attributes

**target** page to go to when the button is clicked   
use _prefix(min..max)_ to go to a random page  
```
      <Button target="page(2..10)">Continue</Button>
```

### Optional attributes:

**if-set** button is only shown if the flags listed have been set   
**if-not-set** button is only shown if the flags listed have not been set  
**onclick** javascript function to run when button is clicked  

```
      <Button target="page(2..10)" onclick="save()" if-set="flag1+flag2" if-not-set="flag3">Save</Button>
```