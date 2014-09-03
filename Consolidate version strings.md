Currently, we a redundancy.

We have the project's version string written in several files:

 * `package.json`
 * `docs/conf.py`
 * `bower.json`
 * `_config.yml`

There should be "one source of truth" for this project's version.

The rest should be automated.

Perhaps using something like [kswedberg](https://github.com/kswedberg/grunt-version).