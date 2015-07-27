## Using the Legacy Skin and Editor Styles

WYMeditor version 1.0 made some significant changes to the default skin
and editor styles.
For folks who need the old UI,
we've included a skin and iframe to meet their needs.

These are both labeled as `legacy`.
To use them,
first load the legacy skins CSS and JavaScript,
then choose those options on editor initialization:

```js
$(function() {
    $('.wymeditor').wymeditor({
        iframeBasePath: "../wymeditor/iframe/legacy/",
        skin: "legacy"
    });
});
```

See [Example 21-legacy](http://wymeditor.github.io/wymeditor/dist/examples/21-legacy.html)
for a demonstration of the pre-1.0 user interface.

### Deprecation

It's easy to provide
your own skin and iframe, though,
so these will be removed
according to WYMeditor's deprecation policy.

## No More Skin Auto-loading

Versions of WYMeditor prior to 1.0
would use JavaScript to automatically load
your chosen skin's JavaScript and CSS.
While this was a small first-usage usability improvement,
it created some "magic" that quickly became confusing
when it came time for an optimized,
production-ready deployment.
In production,
you should be looking to reduce the number of HTTP requests
as much as possible,
which means including the skin's assets
along with your other combined/minified/compressed assets.

The default WYMeditor distribution
now includes all skin JavaScript and CSS
as part of the bundle.
They're only activated
based on your choice of `skin` option, though.
For enhanced optimization,
you can create your own WYMeditor bundle
only containing the skin that you will load,
but that will be a very low-impact optimization
for most users,
as the amount of CSS/Javascript
in a skin is very small
relative to the impact of WYMeditor itself.

For more details,
see [the documentation](http://wymeditor.readthedocs.org/en/latest/using_wymeditor/using_skins.html#loading-a-skin).

### Options Removed

* `skinPath`

## No More CSS Configuration Options

Versions prior to 1.0 had various options
that supported the ability to set CSS rules
on various editor and dialog components.
In the spirit of "no more skin auto-loading" (see above),
and moving WYMeditor closer to just an idiomatic collection
of JavaScript/CSS/HTML,
we're no longer supporting those options.
All of the things that were previously accomplished with them
can be better-accomplished
by actually including those rules in stylesheets.

If you're having difficulty determining the best strategy for migration
please open an issue
and we'll be happy to document your use case
and help you with a plan.

### Options Removed

* `styles`
* `stylesheet`
* `editorStyles`
* `dialogStyles`

### Methods Removed

* `addCssRules()`
* `addCssRule()`

## No More Language Automatic Loading

Instead of doing an additional HTTP request
to load a language file,
the default WYMeditor distribution comes bundled
with all of the translation files.
If you're creating your own bundle,
you'll need to include those files on the page
before the editor is initialized.

### Options Removed

* `langPath`