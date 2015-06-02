# Android Style Guide

## Naming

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