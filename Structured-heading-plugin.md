## Overview

Create a plugin supporting outlined documents via numbered headings and a table of contents.

## Why?

To encourage well-structured content, we should encourage users to take advantage of properly-nested headers. Often, users take advantage of nested lists to mimic a document's outline, which is not ideal. Lists are more complicated than headers and cause issues when someone wants to put two paragraphs under a section, which is quite reasonable.

## How ?

[CSS Counters](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Counters) can solve this problem for us. It will encourage folks to create properly-nested headers and discourage them from using lists for basically everything.

## But... IE7?

The real wrinkle is that IE7 doesn't support CSS counters. We'll need to write a javascript shim to mimic counters. [this](http://stackoverflow.com/questions/8212738/css-content-counters-breaks-css-in-ie) will at least allow us to avoid CSS parsing errors in IE7.

## Ticket breakdown

Ideas for breaking this in to reasonably-sized tickets.

### Counters in IE8+

Get the plugin working without the shim.

### Shim for IE7

Add the shim for including in IE7.

#### Numbering with stand-alone polyfill
#### Mimic styling of numbering form CSS counters in editor and raw
#### Integrate creating and removing numbering in the editor
#### 

### Better header selection

Modify the way headers work when using this plugin so that you can only mark an element as a header or not as a header. The heading starts at the same level as the previous heading.

Then, the user will use the indent/outdent buttons to change the header size.

### Add Table of Contents support

Add the option to show a panel similar to the HTML panel at the top of the document that contains a Table of Contents based on the headers.
If enabled, saving the xhtml will add a special `<div class="wym-table-of-contents">` at the top of the content. The TOC won't actually be visible in the editor, though.

### Support changing an ordered list to headers

If you have an ordered list like:
```
1. Foo
  a. baz
  b. baz
  c. baz
2. Bar
  Some content
3. Buzz
  * blah
  * blah
  * blah
```

The user should be able to select the "Heading" container inside Foo, Bar or Buzz (but not baz, some content, etc). This would turn it and any subsequent `li` elements at the same level into headers at the appropriate level of nesting (according to what kind of headers were before it).