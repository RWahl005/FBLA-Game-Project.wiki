# Event System
## Making an event function.
To make an event function you need to implement IEventHandler. To do this put IEventHandler next to the class name as shown below.
```c#
public class test : IEventHandler{}

public class test : MonoDevelop, IEventHandler{} //If it is a unity based script.
```
Then you need to make a new method. The method can be named anything. (It must be public and returns void)
```c#
public void myExampleEvent(){
}
```
Then you need to add a parameter. The parameter is an event class. A list of event classes are listed down below. The parameter name can be anything. (Naming conventions are e or event).
```c#
public void myExampleEvent(CarHitTriggerEvent e){
}
```
Then what you need to do is add an attribute. The attribute tells the computer that the method is an event method.
```c#
[EventHandler]
public void myExampleEvent(CarHitTriggerEvent e){
}
```
## Registering the Event Method(s)
To register the event you need to call the api. 
```c#
void Start(){
    GameAPI.api.registerHandler(this);
}
```
Now you are done!   
Overall Code:
```c#
public class test : MonoDevelop, IEventHandler{
    void Start(){
        GameAPI.api.registerHandler(this);
    }

    [EventHandler]
    public void myExampleEvent(CarHitTriggerEvent e){
    }
}
```