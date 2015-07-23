[**Node and npm:**](https://nodejs.org/download/) Download and install

## Node Libraries

[**node-uuid:**](https://github.com/broofa/node-uuid) `npm install node-uuid`

## Building Tools

[**Browserify:**](http://browserify.org/#install) `npm install -g --save-dev watchify`

[**Babelify:**](https://babeljs.io/docs/setup/#browserify) `npm install --save-dev babelify`

[**Watchify:**](https://github.com/substack/watchify) `npm install -g watchify` 

From the src/app/ folder, run:

`watchify appSetup.js -t babelify -v --outfile "../../3DuFapp.js`

## Testing Tools

[**Mocha:**](http://mochajs.org/) `npm install -g mocha`

[**Mocha-traceur:**](https://github.com/domenic/mocha-traceur) `npm install mocha-traceur --save-dev`

[**Should.js:**](https://github.com/tj/should.js/) `npm install should --save-dev`

From the src/ folder, run: 

`mocha --compilers js:mocha-traceur`

