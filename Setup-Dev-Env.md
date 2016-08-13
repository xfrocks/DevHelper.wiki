There are two ways to setup development environment that is compatible with DevHelper:

1. Symlink: easier to use but dev env must be linux-based
1. Docker: flexible and works everywhere with `docker` installed

# Assumptions
`/path/to/addons` is the path on your dev env that contains all add-ons under development.

`/path/to/xenforo` is the path on your dev env that contains XenForo source.

`addOnId` is your add-on ID.

Each add-on must be in its own directory (named as the add-on ID) and have this structure:
```
/path/to/addons/addOnId
    |
    |--repo # git repository root
    |   |
    |   |--js
    |   |   └--addOnId
    |   |       └-- full 
    |   |           |-- # javascript files (will be minified)
    |   |           └-- ...
    |   |
    |   |--library
    |   |   └--addOnId 
    |   |       |-- # PHP scripts
    |   |       └-- ...
    |   |
    |   └--styles
    |       └--default
    |           └--addOnId
    |               |-- # all other assets
    |               └-- ...
    |
    └--upload # files for distribution will be exported here
```


## Setup with symlinks
After setting up XenForo for your favourite web server, change directory to `/path/to/addons` and execute `xf-new-addon addOnId /path/to/xenforo`. For new add-on, this command with create the directory structure as described above 👆. Then it will create symlinks for all inner `addOnId` directories:

* `/path/to/addons/addOnId/repo/js/addOnId` -> `/path/to/xenforo/js/addOnId`
* `/path/to/addons/addOnId/repo/library/addOnId` -> `/path/to/xenforo/library/addOnId`
* `/path/to/addons/addOnId/repo/styles/default/addOnId` -> `/path/to/xenforo/style/defaults/addOnId`

## Setup with Docker