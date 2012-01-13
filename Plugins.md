# Plugins
The WYMeditor includes a simple plugin which demonstrates how easy it is to write plugins for WYMeditor. See [[Plugin-system-hooks]] for more details.

_Note: Next versions will use a more advanced events handling architecture which will allow a better interaction between plugins and the editor._

# Writing your own plugins
See [[Writing Plugins]] for more info on creating your own plugins.

# Plugins include in the download

## embed
Add Description

## fullscreen
Add Description

## hovertools

This plugin improves visual feedback by:

displaying a tool's title in the status bar while the mouse hovers over it.
changing background color of elements which match a condition, i.e. on which a class can be applied.

## list
Add Description

## rdfa
Add Description

## resizable
Add Description

## table
Add Description

## tidy
Add Description

# Using third-party plugins
To use a third party plugin (or one you've written yourself) you need to create and init it in the postInit function, passed as an option when you call $().wymeditor().

    postInit: function(wym) {
      //activate the 'tidy' plugin, which cleans up the HTML
      //'wym' is the WYMeditor instance
      var wymtidy = wym.tidy();
      wymtidy.init();
    }

# List of third party plugins

## modal_dialog (by samuelcole)
http://trac.wymeditor.org/trac/attachment/ticket/63/jquery.wymeditor.modal_dialog.js

Replaces the default dialog behaiour (new window) with a modal dialog. Known bug in IE, more information here: http://trac.wymeditor.org/trac/ticket/63
