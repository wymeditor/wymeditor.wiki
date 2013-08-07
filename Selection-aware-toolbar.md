# Selection-Aware Toolbar

A common request is for toolbar items to do things based on the user's current selection. Right now, you have to do this via plugins, hack on internals and manage your own event handlers. That's annoying. Let's use the `toolsItems` option to support this directly.

## Use-Cases That Should Be Supported

* Hiding a toolbar button if it's not applicable to the current selection
* Changing the icon on a toolbar because it's already been applied to the selection (eg. highlight the bold button when the text is already bold)

## Proposed API

Add the following (optional) parameters to `toolsItems`:

### selectionMatchesClass

If the element in which the cursor currently resides matches `matchSelector`, then this class will be added to the toolbar item. If it doesn't, then this class will be removed (if it exists). 

### selectionMismatchClass

If the element in which the cursor currently resides **doesn't** match the `matchSelector`, then this class will be added to the toolbar item. If it does match, then this class will be removed (if it exists). 

### matchSelector

A jQuery selector string. This selector will be used in combination with the element in which the cursor currently resides to determine which of `selectionMatchesClass` or `selectionMismatchClass` should apply. It simply calls [is](http://api.jquery.com/is/) on the element with the selector.

### onSelectionChange

In addition to the selectors and matching class, this callback will executed whenever the cursor might have moved to a new element. It should accept the arguments `(selectedElement, $toolbarItem)`.

## Implementation

### `updateToolbarState`

Write a method called `WYMeditor.editor.prototype.updateToolbarState(selectedElement)` that will:

1. Store the `selectedElement` in a variable on the editor. If the current `selectedElement` matches the previously-stored `selectedElement`, then nothing has changed, so we can just return without performing any of the checks. 
2. Loop through all of the `toolsItems` 
3. For any of them that have a `matchSelector`, determine if the selector matches, and turn on and off the appropriate classes. If the `selectedElement` is null, then we can shortcut this by just using the `selectionMismatchClass` everywhere.
4. Perform another loop and call the `onSelectionChange` handler for any items that have it.

### Register event handlers

When any event happens that could change which element is currently selected, we should call:
```
wym.updateToolbarState(wym.selected())
```

#### Events To Handle

We'll need to add hooks so that `updateToolbarState` is called after any of these methods run:

* `wym.exec`
* `wym.container`
* `wym.fixBodyHtml`
