Shows a clickable button   
**target** page to go to when the video finishes  
use _prefix(1..10)_ to choose a random page
**if-set** will only play if the flags listed have been set   
**if-not-set** will only play if the flags listed have not been set  
**onclick** javascript function to run when button is clicked  

```
      <Button target="Page7" onclick="ButtonClicked()" if-set="flag1+flag2" if-not-set="flag3"/>
```