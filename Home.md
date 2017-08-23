Welcome to the mulle-bootstrap wiki! 

This wiki (should) document the newest version of mulle-bootstrap.

## Setup Topics

* [Managing your own libraries](//github.com/mulle-nat/mulle-bootstrap/wiki/Managing-your-own-libraries)
* [Dealing with third party binaries](//github.com/mulle-nat/mulle-bootstrap/wiki/Dealing-with-third-party-binaries)

## Technical Topics

* [How repositories are fetched (and built)](https://github.com/mulle-nat/mulle-bootstrap/wiki/How-repositories-are-fetched-(and-built))
* [Introduction to the different settings types](https://github.com/mulle-nat/mulle-bootstrap/wiki/Understanding-the-different-setting-types)
* [How settings are handled](https://github.com/mulle-nat/mulle-bootstrap/wiki/How-settings-are-handled)
* [List of all settings](https://github.com/mulle-nat/mulle-bootstrap/wiki/List-of-all-setting-keys)

## Build Topics

* [Writing a custom build script](//github.com/mulle-nat/mulle-bootstrap/wiki/Writing-a-build-script)
* [Configure for parallel release and debug builds (and even various SDKs)](https://github.com/mulle-nat/mulle-bootstrap/wiki/Configure-to-have-parallel-release-and-debug-builds-(and-even-various-SDKs))


## Hacking

* [Get dependencies and addictions location from inside CMakeLists.txt](//github.com/mulle-nat/mulle-bootstrap/wiki/Get-dependencies-and-addictions-location-from-inside-CMakeLists.txt)
* [Use mulle-bootstrap log and trace functions in your own scripts](//github.com/mulle-nat/mulle-bootstrap/wiki/Using-the-mulle-bootstrap-function-library-in-your-scripts)

## Tips and Tricks

#### Get the mulle-bootstrap WIKI as `wiki` in your project 

This will create a local clone only, by not using the -g option with settings:

```
mulle-bootstrap -s init -n # if not already ...
mulle-bootstrap settings -r -a embedded_repositories 'git@github.com/mulle-nat/mulle-bootstrap.wiki.git;wiki'
mulle-bootstrap fetch
```
