
## TAR

tar only XML files and pipe to stdout:

    find . -type f -name "*.xml" | tar cz --files-from=-

copy tree to another machine, in a directory you don't normally have access to:

    (cd /some/dir && tar cz foo) | ssh server "(cd /public/dir && sudo tar xvz -C private/subdir)"