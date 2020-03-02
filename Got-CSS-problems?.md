I had a problem whereby I couldn't get my browser to see changes in my .scss files.

Before doing the following, make sure you've tried hard-reloading (shift-command-R), emptying the cache, and other fixes like those.

To fix this (and I'm not confident that all steps were necessary), I did the following:

1. bin/drebuild
2. docker exec -it [the container id of local/tvs_web] bin/webpack-dev-server

The clue to doing this was discovered at the top of webpacker.yml:

```
# Note: You must restart bin/webpack-dev-server for changes to take effect
```

The comment was introduced by this commit: https://github.com/DFE-Digital/teacher-vacancy-service/blob/28bd5525644c3548d7d2db2958e433a8463cd44c/config/webpacker.yml#L1