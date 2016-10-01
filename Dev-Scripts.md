Dev Scripts
===========

the [package.json](https://github.com/marcoslhc/restaurant-inspections-webapp/blob/master/package.json) file contains the following scripts:

```json
// Partial rendering of the package.json
{
    "scripts": {
        "postinstall": "typings install",
        "sass": "node-sass  --include-path ./node_modules/bourbon/app/assets/stylesheets --include-path ./node_modules/bourbon-neat/app/assets/stylesheets",
        "lite": "lite-server",
        "typings": "typings",
        "build:css": "node-sass ./src/css/ -o ./dist/ --include-path ./node_modules/bourbon/app/assets/stylesheets --include-path ./node_modules/bourbon-neat/app/assets/stylesheets",
        "build": "browserify src/ts/main.ts -p tsify -t babelify -o dist/bundle.js",
        "watch": "watchify src/ts/main.ts -p tsify -t babelify -o dist/bundle.js",
        "start": "npm run build && concurrently \"npm run watch\" \"npm run lite\"",
        "mockui": "concurrently \"sass --watch mock-ui/sass/main.scss:mock-ui/css/main.css\" \"npm run lite -- -c mock-ui/bs-config.js\""
    }
}
```

Main Scripts
------------

### Start
Start build the app with browserify and runs the lite server, watches for changes in the code to rebuild the app and refresh the browser

This will be the entry point to develop

### Build
Runs browserify to build the JS app

### Build:css
Runs sass to build the css

Helper Scripts
--------------

### watch
Builds the app with every change in the files

### sass
Build the css files (currently not watched)

### lite
Runs the lite server (a wrapper around BrowserSync)

Internal Dev Scripts
--------------------

### Typings
Runs typings to generate the type inference files declared in 

### Postinstall
Runs after npm install and currently is used only to generate the typings files before beginning to work in the repo
