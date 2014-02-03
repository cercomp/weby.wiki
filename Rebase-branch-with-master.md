supposing you are in your feature branch

``` bash
$ git checkout master
$ git pull --rebase
$ git checkout <feature_branch>
$ git rebase master

# fix conflicts if have

$ git push --force
```

