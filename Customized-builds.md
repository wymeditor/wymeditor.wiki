# Customized Builds

With the merging of [#427](https://github.com/wymeditor/wymeditor/pull/427) putting us in the magical [Gruntjs](http://gruntjs.com/) ecosystem, we have lots of options for improving the build process. 

## Huge Performance Gains

Right now, the biggest performance problem WYMeditor has is that just initializing the editor takes an insane number of HTTP requests. HTTP requests are really bad. Having everything in one big file would be really bad from a development perspective, but luckily, grunt can do all of the things.

[yoeman build](https://github.com/yeoman/yeoman/wiki/yeoman-build) is where we should steal the ideas. Ideally, we could get up and running on yoeman itself, but if not, we can at least try and borrow their good things.

The big wins will be:

### `jquery.wymeditor.js` includes the plugin files

Use `r.js` to minify and include all of the chosen plugin javascript files to the main file, avoiding a separate HTTP request for each plugin.

### Sprite and compress all of the images

Use something like [grunt-oversprite](https://github.com/iAdramelk/grunt-oversprite) to put all required images in one file so that we don't need 30 HTTP requests just for images. Also use whatever yeoman-build uses to actually perform image compression on that sprite for a payload reduction.

### Inline and cache bust `wymiframe.html`

In-lining the skin javascript and CSS to the iframe, and use a cache-busting name for the iframe HTML file so that you can safely cache it forever.
Also, by default, use a CDN version of jQuery in the popup windows so that it's more likely to already be cached (although it would be better to just not use popup windows at all, so that we didn't have to worry about that nonsense).

## Customized Build Site

That's all well and good, but most folks will have a hard time making configuration changes to actually choose their iframe, skin and plugins at build time. But luckily, bootstrap open-sourced their [bootstrap-server](https://github.com/twbs/bootstrap-server), which does a very similar thing. We could build off of that to allow people to check some boxes and then get a hyper-optimized version of WYMeditor.

## Other performance gains

### Include the translations without an HTTP request

We should also stop using an HTTP request to load the translations. Instead, at build time, we should concatenate them all in to the main file and cut out the HTTP request.
