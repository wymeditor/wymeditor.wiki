## Shahar thinks
So, I've written [this thing that handles history (undo/redo) of Objects](https://github.com/mightyiam/object-history).

Question is, how do we get our document converted into an object and how do we convert it back into DOM.

```
CHANGE => (DOM TO OBJECT) => OBJECTHISTORY
UNDO/REDO => OBJECTHISTORY => OBJECT TO DOM
```

And selection should be saved and restored as well, in these two actions.

So, the first thing I have in mind is whether the DOM could be converted to [minidom](https://github.com/montagejs/minidom). I'm looking into a way to do this. One way would be to convert the DOM to an HTML string and then input that into minidom (that's the only native way to create minidoms, it seems. It uses `parse5` for that). Then, we could get the document from `minidom` back as an HTML string with its `innerHTML` method. I wonder what this will do to performance, because the first part of this would occur on probably every word typed.

But, that is silly. Because if we convert to an HTML string, then we may as well keep the history as an HTML string and that's that. In this case, I don't see use for `minidom`. In this case, `object-history` should have some string diffing mechanism integrated. Currently, it simply replaces strings which are not equal.

The plan for the initial implementation is:

1. `.getCurrentState` (if you can think of a better name, go for it)
1. `.addHistory` (which calls `.getCurrentState`, and then uses `object-history`)
1. bind `.addHistory` to some events in the editor