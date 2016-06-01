# The Gulp Script
PortalTS uses Gulp to automatize some boring operation and building process. In the following, all the available commands will be described.


## Gulp bower
The `gulp bower` command automatize the installation of the bower dependencies in the various modules.
The script searches for `bower.json` files inside the `public` folder of each module. If the file is found, then it execute
the `bower install` command.
It is important to notice that if a `bower.json` file is not directly inside the `public` folder of the module, then it is ignored.


## Gulp clean
The `gulp clean` command simply deletes the `build` folder.

## Gulp copy
The `gulp copy` command copies all the non-typescript files from the `pmodules` folder to the `build/pmodules` folder.
It is important never edit static files (like templates or css) inside the `build/pmodules` folder, but modify the standard file and then use the `gulp copy` command to copy the modification to the `build` folder.

## Gulp compile
The `gulp compile` command compiles all Typescript files into standard Javascript files to the `build` folder.

## Gulp doc
The `gulp doc` generate the JSDoc documentations. This script searches for files with the following name `*API.ts` inside the root folder of each module. Thus, if a file named `someModuleAPI.ts` inside `pmodules/someModule/` exists, than a documentation file is generated.
The output of this script is a folder with the path `../portalTS-wiki/docs` with respect to the root folder of portalTS. In the `someModuleAPI.ts` example, a file named `someModuleAPI.md` will be generated inside  `../portalTS-wiki/docs`.
The outputs are markdown files that can be directly uploaded to the GitHub wiki.

## Gulp build
The `gulp build` is the most important command.
It performs the execution (in this order) of the following commands:

1. `gulp clean`
2. `gulp compile`
3. `gulp copy`

With this command it is possible to create a fresh new build of portalTS.
