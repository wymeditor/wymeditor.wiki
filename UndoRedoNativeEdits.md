# Registering history points following native edits

This is part of the [undo/redo specification](UndoRedo#handling-edits-by-native-code).

A `registerHistoryPoint` function will register a history point.

A `registerPossibleHistoryPoint` will wrap around and will call only if a change has been made, according to comparison. This document describes when `registerPossibleHistoryPoint` will be called, following edits which are performed by native browser code (in contrast with edits through the DOM API).

## Keyboard input changes

Changes by keyboard input will be handled such that an undo history point will not be registered upon each single character change, but more wisely.

Keystrokes since the last `registerPossibleChange` call will be counted.

These are keystrokes that are:

* While the document is focused
* Assumed to induce a change, according to the pressed key

After some constant number, the `registerPossibleChange` will be called.

## Mouse drags changes

`registerPossibleChange` calls will be fired on any mouse event within the document (is there any browser event that we can rely on which will allow us to reduce these checks?).

## Paste events

`registerPossibleChange` will be called from the `onPaste` event ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement.onpaste), [MSDN](http://msdn.microsoft.com/en-us/library/ie/ms536955.aspx)).

[Can I use](https://www.google.com/moderator/#9/e=ae425&q=ae425.705222&g=onpaste) this?