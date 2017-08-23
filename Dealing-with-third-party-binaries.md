I have some Frameworks from Crashlytics, that I want to place into `dependencies`.
How can that work ?

I move everything into `dependencies` how I like it. 
Then I tar - in this case the frameworks -  everything together like so:

```
mkdir tars

cd dependencies
tar cfz ../tars/Crashlytics.tgz Frameworks/Crashlytics.framework
tar cfz ../tars/Fabric.tgz Frameworks/Fabric.framework
cd ..
```

Finally I add the tarballs to mulle-bootstrap.

```
mulle-bootstrap -r -g tarballs `tars/Crashlytics.tgz`
mulle-bootstrap -r -g -a tarballs `tars/Fabric.tgz`
```

Now whenever the dependencies are remade, the tarballs will be installed into dependencies.

