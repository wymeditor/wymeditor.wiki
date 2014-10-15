Shahar:
So, I've written this thing that handles history (undo/redo) of Objects.

Question is, how do we get our document converted into an object and how do we convert it back into DOM.

CHANGE => (DOM TO OBJECT) => OBJECTHISTORY
UNDO/REDO => OBJECTHISTORY => OBJECT TO DOM

And selection should be saved and restored as well, in these two actions.

So, the first thing I have in mind is whether the DOM could be converted to minidom.