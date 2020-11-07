Here's one way to do that.

1. Use Git to synchronize your files.
2. Use `.gitignore` to tell Git what files not to track and therefore also not synchronize.

Here is an example `~/.emacs.d/.gitignore`:

```
/var/recentf-save.el
```

Also see https://github.com/tarsius/no-littering/issues/20.