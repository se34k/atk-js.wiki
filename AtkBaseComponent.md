AtkBaseComponent is the base component every ATK UI component extends. It provides several functions to manipulate the displayed component (which is nothing but a simple HTMLNode), for example to add, remove, replace and move children and listen for DOM events.

## Usage
AtkBaseComponent does not require any parameters when calling its constructor. <br>
```js
let baseComponent = new AtkBaseComponent();
```

## Functions
|Function name |Parameters |Explanation |
--- | --- | ---
|`add(component)`|`component`|Adds another ATK component (which has to extend AtkBaseComponent) as a child to this one|
|`remove(component)`|`component`|Removes an already existing child to this component as a child|
|`replace(oldcomponent, component)`|`oldcomponent`, `component`|Replaces an existing child with another component|
|`clear()`||Removes all children components|
|`getChildren()`||Returns an array of all children to this component|
|`move(parent)`|`parent`|Moves this component to another component, i.e. removes itself as a child to its current parent and becomes a child of the specified new one|
|`isChildOf(component)`|`component`|Returns whether this component's HTMLNode is a child of the specified component's one|
|`setVisibility(isVisible)`|`isVisible`|Makes this component invisible/visible depending on the specified value for `isVisible`|
|`addClass(className)`|`className`|Adds a CSS class to this component|
|`removeClass(className)`|`className`|Removes a CSS class from this component|
|`toggleClass(className)`|`className`|Toggles a CSS class, i.e. removes it if it is already added, adds it if it is not|
|`switchClass(oldClassName, newClassName)`|`oldClassName`, `newClassName`|Removes `oldClassName`, adds `newClassName`|
|`hasClass(className)`|`className`|Returns whether this component's class list contains the specified class|
|`setInnerText(innerText)`|`innerText`|Sets this component's innerText|
|`getInnerText()`||Returns this component's innerText|
|`getParentElement()`||Returns this component's HTMLNode's parent node|
|`setParent(parent)`|`parent`|Sets this component's parent component|
|`getParent()`||Returns this component's parent component|
|`getTopParent()`||Gets the component that is on top of the ancestor hierarchy this component is part of|
|`isEventTarget(event)`|`event`|Returns whether this component's HTMLNode is the target of the specified event. **Please note that this refers to native JS events**|
|`isInEventChain(event)`|`event`|Returns whether this component is included in the chain of event propagation. **Please note that this refers to native JS events**|
|`setTheme(theme)`|`theme`|Sets this component's theme|
|`getTheme()`||Returns this component's theme|
|`removeTheme(theme)`|`theme`|Removes this component's theme|
|`themeSet()`||Returns whether a theme is set for this component|
|`setFlag(flag, value)`|`flag`, `value`|Sets the specified flag to the given value|
|`getFlag(flag)`|`flag`|Returns the specified flag's value|
|`removeFlag(flag)`|`flag`|Removes the specified flag|
|`flagExists(flag)`|`flag`|Returns whether the specified flag is set|
|`getStyleManager()`||Returns this component's StyleManager|
|`focus()`||Focuses this component's HTMLNode|
|`setHTML(html)`|`html`|Sets this component's HTMLNode. **Attention: This function should only be used in constructors for custom components**|
|`getHTML()`||Returns this component's HTMLNode|

## Flags
This component does not make use of any flags.

## Events
|Event name |Event description
--- | ---
|click|Triggered when this component's HTMLNode fires the `click` event|
|dblclick|Triggered when this component's HTMLNode fires the `dblclick` event|
|contextmenu|Triggered when this component's HTMLNode fires the `contextmenu` event|