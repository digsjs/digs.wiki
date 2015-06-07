# File Organization

## Directory Structure

All projects in the **digsjs** org should have a common directory structure.

- `./test/`: Parent directory for test files; could contain a `fixture.js` and `.eslintrc`
- `./test/unit/`: *Unit* tests; should have extension `.spec.js`
- `./test/e2e/`: *Integration* tests; should have extension `.spec.js` 
- `./bin/`: Executable files; should have `.js` extension and corresponding entry in the `bin` prop of `package.json` (with ext stripped)
- `./scripts/`: Contains any scripts listed in `scripts` prop of `package.json`, if necessary; must be `.js` files for cross-platform compatibility
- `./data/`: Transient data; directory should be listed in `.gitignore`
- `./grunt/`: Grunt tasks; should be in a `.yaml` or `.js` file in here.  See docs for [**load-grunt-config**](https://www.npmjs.com/package/load-grunt-config)
- `./grunt/lib/`: If a Grunt task needs another module, put it in here

## `index.js` Files

Regarding `index.js` files:

- `./index.js`: This should be present in all packages, and export `require('./lib')` if it exists; otherwise do whatever it does
- `./lib/**/index.js`: Every directory within `./lib/` inclusive should have an `index.js` which, at minimum, requires all other modules within its directory, and exports them by their proper names

## Symlinked Files

Regarding symlinked files: 

The following files are symlinked from [**digs-dev**](https://github.com/digsjs/digs-dev) upon running `npm install` in a working copy.  They should not be modified (unless you are modifying them within **digs-dev**), nor should they be removed from `.gitignore`:

- `./.editorconfig`
- `./.eslintignore`
- `./.eslintrc`
- `./Gruntfile.js`
- `./grunt/bump.yaml`
- `./grunt/devUpdate.yaml`
- `./grunt/mochacov.yaml`
- `./grunt/testfile.js`

*If you need to modify the above files, do it in* ***digs-dev***.
