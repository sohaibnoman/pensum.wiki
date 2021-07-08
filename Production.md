# Production Guidelines

First to put something into production, make sure relevant issues are done and the application is gone through the testing face. Then add a new tag

```
git tag vX.X.X
``` 

This will tag the current commit and you are rest to push, also `git tag` will show all available tags, to push run this command

```
git push --tags
```

Codemagic should catch this tag, and run the production workflow. When done you still need to submit the app for review on Apple Store Connect and publish reviewed changes on Goole Play Console.

### Cherry Picking

If some bugs wonders out on a release this need to be handled by fixing the bug in the main branch then, cherry picking into a release branch to create a release branch first enter the tagged version

```
git checkout vX.X.X
```

Now you can create a branch and switch to it with

```
git switch -c <branch-name>
```

Find the id of the commit you want to cherry-pick should by 6 char id shown by

```
git log --decorate --oneline --graph --all
```

Then cherry pick that id inside the release branch

```
git cherry-pick <commit-id>
```

To get inn multiple commits use

```
git cherry-pick <commit-id1> <commit-id2> ...
```

Now add a new tag and push to master, then switch back to main branch. If another push is needed with the same tag, the tag can be moved to another commit by

1.Delete the tag on any remote before you push
```
git push origin :refs/tags/<tagname>
```
2. Replace the tag to reference the most recent commit
```
git tag -fa <tagname>
```
3. Push the tag to the remote origin
```
git push --tags
```

More info given here:
* Git Tags: https://stackoverflow.com/questions/35979642/what-is-git-tag-how-to-create-tags-how-to-checkout-git-remote-tags