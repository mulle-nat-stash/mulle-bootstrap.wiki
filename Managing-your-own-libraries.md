Generally you rarely edit third party libraries. 
But your own libraries are a different matter.
Here is how you can deal with that.


#### You are not sharing your own library ever 

If you are not sharing your own library, you logically can't share the whole
project. So an abolute file URL is OK.

Add the absolute URL to your repositories:

```
mulle-bootstrap settings -g -r -a repositories /home/nat/src/project
```

If it is not a git repository, you must use a symlink (see tips for more about symlinks):

```
mulle-bootstrap settings -g -r -a repositories /home/nat/src/project;;;;symlink
```

> Hint: You can also use expansion variables here to make the absolute paths somewhat
> more palatable.
>
> ```
> mulle-bootstrap settings -g -r -a repositories '${SOURCE_HOME}/project'
> mulle-bootstrap expansion SOURCE_HOME "/home/nat/src"
> ```

#### You are or will be sharing your own library

Add a (possibly non-existent) URL to your mulle-bootstrap \"repositories\"

```
mulle-bootstrap settings -g -r -a repositories https://github.com/nat/project.git
```

Add the repository parent directory to the search path:

```
mulle-bootstrap config search_path "/home/nat/src:`mulle-bootstrap config search_path`"
```

## Personal Tip 

I generally prefer my own libaries to be symlinked, because I can
then edit them and don't have to commit/push code locally.

So I generally configure for symlinks and put my source code directories
into the `search_path`:

```
mulle-bootstrap config symlinks 'YES'
mulle-bootstrap config embedded_symlinks 'YES'
mulle-bootstrap config search_path '/Volumes/Source/srcO:/Volumes/Source/srcM'
``` 

