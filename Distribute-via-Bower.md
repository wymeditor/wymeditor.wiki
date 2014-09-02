# Distribute via Bower

Currently, we use Bower for setting up of the development environment.

It is our intention to distribute WYMeditor via Bower.

## Bower distribution will include only WYMeditor itself

Regarding [@travi's concerns](https://github.com/wymeditor/wymeditor/pull/502#issuecomment-54080215), it should be clarified that the WYMeditor blob that will be distributed via Bower, will include only itself.

This is in contrast to the current distribution, which includes, concatenated together with WYMeditor, specific versions of two of the three libraries that WYMeditor depends on; Rangy and 'jquery.browser'.

In the Bower distributed WYMeditor, these libraries will be specified as dependencies, as is expected with Bower.