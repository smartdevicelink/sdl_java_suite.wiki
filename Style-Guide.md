# Android Style Guide

## Naming
All naming should follow [Google's Java naming conventions](http://google.github.io/styleguide/javaguide.html#s5-naming).
### Package names
Package names are all lowercase with consecutive words simply concatenated together. There are no spaces/special characters/underscores.  For example,

```java
com.sdl.newpackage
```
NOT
```java
com.sdl.new_package
com.sdl.newPackage
```


### Functions and variables
```java
// Function and variable names
public void myFunctionShouldBeNamedLikeThis(Object myVariable) {
}
````

##Best Practices

###Saving instances of services and activities
Don't save instances of services or activities to pass them around to other classes. It's better to use built in methods (intents, binding, etc) when available. Otherwise, use custom interfaces to pass around.
(Code example coming)

###Static Instances
Don't use them. Ok, you can use them, but only when you absolutely need to. How that is defined is if there is really only either one place of input or output.  