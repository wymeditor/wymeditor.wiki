# Install jQuery
You need to have jQuery setup before setting up wymeditor, for details see here
<http://docs.jquery.com/Tutorials:Getting_Started_with_jQuery>

# Including the wymeditor files
1) Download the files as a ZIP or by clone them using Git

 <http://#> (fill this in if there's a file!) or ´git clone https://github.com/wymeditor/wymeditor.git´

2) Copy the folder ´src/wymeditor´ to your websites directory.

3) Include the file 'wymeditor/core.js' in your HTML. You only need to include the core, when you first initialise an editor it will automatically include anything else it needs.

        <script type="text/javascript" src="/js/jquery/wymeditor/core.js"></script>

# Creating a wymeditor
To create a wymeditor use $(_selector_).wymeditor(_options_).

For available options see [[Customization]].