Welcome to the mulle-bootstrap wiki! 

This wiki (should) document the newest version of mulle-bootstrap.

## Setup Topics

* [Managing your own libraries](//github.com/mulle-nat/mulle-bootstrap/wiki/Managing-your-own-libraries)
* [Dealing with third party binaries](//github.com/mulle-nat/mulle-bootstrap/wiki/Dealing-with-third-party-binaries)
* [Configure for parallel release and debug builds (and even various SDKs)](https://github.com/mulle-nat/mulle-bootstrap/wiki/Configure-to-have-parallel-release-and-debug-builds-(and-even-various-SDKs))


## Technical Topics

* [How repositories are fetched (and built)](https://github.com/mulle-nat/mulle-bootstrap/wiki/How-repositories-are-fetched-(and-built))
* [Introduction to the different settings types](https://github.com/mulle-nat/mulle-bootstrap/wiki/Understanding-the-different-setting-types)
* [How settings are handled](https://github.com/mulle-nat/mulle-bootstrap/wiki/How-settings-are-handled)
* [List of all settings](https://github.com/mulle-nat/mulle-bootstrap/wiki/List-of-all-setting-keys)

## Hacking

* [Get dependencies and addictions location from inside CMakeLists.txt](//github.com/mulle-nat/mulle-bootstrap/wiki/Get-dependencies-and-addictions-location-from-inside-CMakeLists.txt)
* [Use mulle-bootstrap log and trace functions in your own scripts](//github.com/mulle-nat/mulle-bootstrap/wiki/Using-the-mulle-bootstrap-function-library-in-your-scripts)
* [Writing a custom build script](//github.com/mulle-nat/mulle-bootstrap/wiki/Writing-a-build-script)

## Tips and Tricks

#### Get the mulle-bootstrap WIKI as `wiki` in your project 

This will create a local clone only, by not using the -g option with settings:

```
mulle-bootstrap -s init -n # if not already ...
mulle-bootstrap settings -r -a embedded_repositories 'git@github.com/mulle-nat/mulle-bootstrap.wiki.git;wiki'
mulle-bootstrap fetch
```

#### Hacking mulle-bootstrap itself

If you want to hack on mulle-bootstrap, I'd recommend to get
[Sublime Text](//www.sublimetext.com) and [install the linter plugin](//blog.codybunch.com/2016/01/25/Better-Bash-with-Sublime-Linter-and-ShellCheck/) to use [Shellcheck](//www.shellcheck.net). It
simplifies shell scripting by an order of magnitude.


### Links

* [FAQ](FAQ.md)
* [mulle-bootstrap: A dependency management tool](https://www.mulle-kybernetik.com/weblog/2015/mulle_bootstrap_work_in_progr.html)
* [mulle-bootstrap: Understanding mulle-bootstrap (I)](https://www.mulle-kybernetik.com/weblog/2016/mulle_bootstrap_how_it_works.html)
* [mulle-bootstrap: Understanding mulle-bootstrap (II), Recursion](https://www.mulle-kybernetik.com/weblog/2016/mulle_bootstrap_recursion.html)

