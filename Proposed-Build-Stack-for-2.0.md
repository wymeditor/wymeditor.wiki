For WYMeditor 2.0 I'm hoping we can go with an all JS build stack running on NodeJS. The rationale behind this is simple – use tools that makes senese to JS developers. Also setting up the build environment should be really straight forward. It could either be bundled with the source (like 0.5/1.0) or easily installed using `npm`.

**Jake** (build tool)<br />
https://github.com/mde/jake <br />
A port of Rake. If you want to build stuff on Node, Jake seems to be the way to go. 

**Uglify** (minification)<br />
https://github.com/mishoo/UglifyJS/ <br />
Really fast and efficient minifier in pure JS. 

**joDoc** (documentation)<br />
https://github.com/azakus/jodoc-js <br />
Allows writing inline docs in pure Markdown. Not as restricting as most other solutions since it isn't modeled after programming paradigms foreign to JavaScript. Also good for consistency across different platforms (GitHub wiki, issues and comments, the new forum, etc.)

What about Windows users?
------------------------
With a little effort this should run on Windows as well. There are also [prebuilt](http://node-js.prcn.co.cc/) [binaries](http://www.rafaljonca.org/d/nodejs-windows) if you're feeling lazy. 