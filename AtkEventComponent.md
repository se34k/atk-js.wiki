AtkEventComponent is the most basic component of ATK. It provides simple functions to add, remove and trigger event listeners. As JavaScript's EventListeners only work with HTML nodes, ATK implements its own event listener API. ATK event listeners can be set to be triggered each time an event is triggered or only once.

[AtkBaseComponent](https://github.com/se34k/atk-js/wiki/AtkBaseComponent) (and therefore every other ATK component) extends the AtkEventComponent class and can therefore be used to set and trigger events and event listeners.

## Usage
AtkEventComponent does not require any parameters when calling its constructor. <br>
```js
let eventComponent = new AtkEventComponent();
```

## Functions
|Function name |Parameters |Explanation |
--- | --- | ---
|`on(event, executor)`|`event`, `executor`|Registers an executor function to be executed when the given event is triggered|
|`once(event, executor)`|`event`, `executor`|Similar to `on()`, this function sets an executor for an event, but the listener will be removed after execution|
|`trigger(event, [data])`|`event`, _`data`_|Triggers an event, executing all associated executor functions. Data will be given as a parameter to each of those executors if specified.|
|`unregister(event, executor)`|`event`, `executor`|Removes the listener for the specified event with the specified executor|
|`unregisterAll(event)`|`event`|Removes all listeners for the specified event|
|`listenersExistFor(event)`|`event`|Returns either `true` or `false` depending on whether at least one listener exists for the given event|

## Flags
This component does not make use of any flags.

## Examples
Assume we have initialized an AtkEventComponent, like this:
```js
let eventComponent = new AtkEventComponent();
```
We now define an executor function to be used later on. This function will simply log the data it gets as the parameter `name` to the console, enclosed in a nice "Hello, `name`!". Can you already imagine where this is going?
```js
let myExecutor = (name) => {
    console.log("Hello, " + name + "!");
}

```
Now that we have a function to be executed, wouldn't it be nice if it was executed when an event is triggered? To do that, we will register a new event listener to listen for the event `"sayhello"` and execute our function `myExecutor` when it is triggered.
```js
eventComponent.on("sayhello", myExecutor);
```
Let's trigger the event! Let's say - you guessed it - "Hello, world!". In order to do that, we trigger `"sayhello"` and use `"world"` as the parameter:
```js
eventComponent.trigger("sayhello", "world");
```
The console should now log something like this:<br>
`"Hello, world!"`

What a wonderfully complicated way to say "Hello, world!". Realistically, we would of course only use event listeners where it makes sense. I could imagine having an object `person` which, as soon as its attribute `name` is changed, triggers the event "namechange". You could have multiple components which display the person's name, think of contact cards, member lists, etc. Without having to keep track of every single one of those component's yourself, you could have each of them register an event listener for "namechange" on `person` that updates their contents to display the new name as soon as the person decides he wants a new name.