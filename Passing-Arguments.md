```javascript
        function pageLoad() {
            overRide.addButton("title","Function A","","","clickGuess(A,12)","");
            overRide.addButton("title","Function B","","","clickGuess(B,34)","");
        }
        function clickGuess(arg1, arg2) {
            scriptVars.put("guess", arg1);
            scriptVars.put("number", arg2);
        }
```