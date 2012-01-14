Writing a plugin for WYMeditor is quite easy, if you have a basic knowledge of jQuery and Object Oriented Programming in Javascript.

Once you decide the name for your plugin you should create a folder of that name in the plugins folder and then a file called jquery.wymeditor.__plugin_name__.js. You need to include this file in your HTML using a `<script>` tag. For more details on using plugins see [[Plugins]].

For details on interacting with the editor, including the selection, see [[Api]]

# Example plugin

      // wymeditor/plugins/hovertools/jquery.wymeditor.hovertools.js
      // Extend WYM
      Wymeditor.prototype.hovertools = function() {
		  var wym = this;
		  
		  //bind events on buttons
		  $j(this._box).find(this._options.toolSelector).hover(
			function() {
			wym.status($j(this).html());
			},
			function() {
			wym.status('&nbsp;');
			}
		  );
      };

This example extends WYMeditor with a new method 'hovertools', and uses
jQuery to execute a function while the mouse hovers over WYMeditor
tools.

`this._box` is the WYMeditor container, `this._options.toolSelector` is
the jQuery selector, `wym.status()` displays a message in the status
bar.

# Adding a button to the tool bar


(work in progress)
