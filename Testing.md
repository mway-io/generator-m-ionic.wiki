# Add tests
  - yeoman guide - http://yeoman.io/contributing/testing-guidelines.html

## functionality
all flags

## cordova integration
Is it possible to run generator without skip-sdk option so integrations test for cordova are possible?

check platforms, plugins, etc...
Right now travis does not support multiple languages
http://stackoverflow.com/questions/18456611/is-it-possible-to-set-up-travis-to-run-tests-for-several-languages

Only run integration tests when in local environment `!process.env.CI`? similar to [gulpfile](https://github.com/mwaylabs/generator-m/blob/master/gulpfile.js#L21)

## subgenerators
https://github.com/mwaylabs/generator-mcap/tree/master/test
- discussion about testing sub generators on yeoman repo. see https://github.com/yeoman/generator/issues/718
- `withYoRC()` method suggestion for running context. see https://github.com/yeoman/generator/issues/742

## generator update / non-empty dir
https://github.com/yeoman/generator/blob/master/lib/test/run-context.js#L56

## after generation
### jshint/jscs
Test the jscs/jshint compatibility of the generated files
### gulp file
- a more comprehensive and extensive sample app testing other features of the build etc...
  - images
  - more than one route
  - sample bower components (too much overhead?)
- Test the functionality of the gulp file similar to - https://github.com/youngmountain/generator-node-gulp/blob/master/test/test-generated-project.js
### generator m doctor
test components after generation
- bower.json based on answers etc...
