### **Dispatcher.Create** (static method)

Turns the input object into an event dispatcher.

**Inputs**: Object (object) some object to be used as a dispatcher

**Output**: Dispatcher (object) a reference to the newly created dispatcher object

**Example**:
```
var jq = $("body");
Dispatcher.Create(jq);
/* jq can now dispatch events */
```


***


### **Dispatcher.Listen** (static method)

Registers an event handler _with_ the dispatcher _under_ the specified event name.

**Inputs**: Dispatcher (object), Event Type (string), Handler (function)

**Output**: (void)

**Example**:
```
var jq = $("body");
var handler = function(inEvent)
{
   console.log(inEvent);
};
Dispatcher.Create(jq);
Dispatcher.Listen(jq, "Interaction", handler);
```


***


### **Dispatcher.Dispatch** (static method)

Calls all handlers registered under the specified event type, passing in the supplied event object as the single argument

**Inputs**: Dispatcher (object), Event Type (string), Event Object (object)

**Output**: (void)

**Example**:
```
var jq = $("body");
var handler = function(inEvent)
{
   console.log(inEvent);
};
Dispatcher.Create(jq);
Dispatcher.Listen(jq, "Interaction", handler);
Dispatcher.Dispatch(jq, "Interaction", {testProperty:true});
/* the console will output '{testProperty:true}' */
```


***


### **Dispatcher.Dispatch** (static method)

Calls all handlers registered under the specified event type, passing in the supplied event object as the single argument

**Inputs**: Dispatcher (object), Event Type (string), Event Object (object)

**Output**: (void)

**Example**:
```
var jq = $("body");
var handler = function(inEvent)
{
   console.log(inEvent);
};
Dispatcher.Create(jq);
Dispatcher.Listen(jq, "Interaction", handler);
Dispatcher.Dispatch(jq, "Interaction", {testProperty:true});
/* the console will output '{testProperty:true}' */
```