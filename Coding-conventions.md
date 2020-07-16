### Variables / Fields -
* Public variables - varName
* Protected / Private variables - _varName

### Functions - 
* FunctionName()

### Referencing scripts -
* When using it to access script functions put script after object name. E.g. a public script called player would be called: playerScript.
* When referencing a script on another game object, grab the script rather than the entire object.

### Spacing between functions -
* **Put two new lines between each method / function.** It makes it very hard to read through scripts and see where one function ends and another begins without this.

### Commenting -
* After a script is created and (mostly) functional, comments should be left on each block to explain what's going on to reduce the time we need to explain things to each other verbally.

### Header or tooltip -
* Use these for everything that is abstract so that it's easy to understand for non-programming members.

### Coroutines - 
* When using coroutines, make sure you return / yield to end the function. Make sure
the function is wrapped in StartCoroutine(FunctionName()) or it won't execute.
