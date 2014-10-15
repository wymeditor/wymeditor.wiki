## Shahar thinks
So, I've written [this thing that handles history (undo/redo) of Objects](https://github.com/mightyiam/object-history).

Question is, how do we get our document converted into an object and how do we convert it back into DOM.

```
CHANGE => (DOM TO OBJECT) => OBJECTHISTORY
UNDO/REDO => OBJECTHISTORY => OBJECT TO DOM
```

And selection should be saved and restored as well, in these two actions.

So, the first thing I have in mind is whether the DOM could be converted to [minidom](https://github.com/montagejs/minidom). I'm looking into a way to do this. One way would be to convert the DOM to an HTML string and then input that into minidom (that's the only native way to create minidoms, it seems. It uses `parse5` for that). Then, we could get the document from `minidom` back as an HTML string with its `innerHTML` method. I wonder what this will do to performance, because the first part of this would occur on probably every word typed.