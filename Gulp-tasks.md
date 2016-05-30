# Gulp tasks splitter
Your gulpfile.js can grow significantly, splitting it into multiple files is good for maintainability
The idea is the following:
 - In our [gulpfile.js](../blob/master/gulpfile.js), require the task loader
 - The [taskLoader](../blob/master/gulp/taskloader.js) calls a small [utility](../blob/master/gulp/util/scriptFilter.js) to load all tasks that are located in subfiles.
 
# Code coverage task
Generating code coverage is done by using the [istanbul](https://github.com/gotwarlost/istanbul) library. Setting this up is rather simple. The task source is located [here](../blob/master/gulp/tasks/code-coverage.js).

## Front-End
With Angular we use Karma as our test runner. To integrate istanbul into karma, we use the [karma-coverage library](https://github.com/karma-runner/karma-coverage). Everything to have code coverage is configured in the [karma.conf.js](../blob/master/config/karma.conf.js) file. In gulp, we use [gulp-shell](https://github.com/sun-zheng-an/gulp-shell) in order to run Karma from gulp.

## Back-End
For the backend we first build it using a gulp task and then we use [gulp-mocha](https://github.com/sindresorhus/gulp-mocha) to run our test suite. We also hook up gulp-istanbul so we have code coverage for our backend.

## What about TypeScript
We currently have code coverage for our transpiled *.js files but it would be nice if we could see the actual TypeScript files (*.ts) with code coverage.
For that we can use the [remap-istanbul](https://github.com/SitePen/remap-istanbul) library. Does the job very well.

## Coveralls
We use [coveralls.io](http://www.coveralls.io) for our code coverage online. When using [travis-ci](http://travis-ci.org) as our build system, all you need to do is to call the [coveralls library](https://github.com/nickmerwin/node-coveralls) after a successful build in your [.travis.yml](.travis.yml) file.
To test coveralls locally from gulp, you'll need to have a .coveralls.yml file in your root directory that contains the repo_token and service_name.
As you probably noticed already, we have 2 test frameworks (karma and mocha) that produce their own code coverage (lcov.info) file. Coveralls cannot deal with multiple coverage files so we need to merge them.
There is a [lcov-result-merger library](https://github.com/mweibel/lcov-result-merger) but for me it didn't work out very well. It did leave out code coverage files that were not called from a test. Fortunately it seems that you can just append multiple lcov files using gulp-concat.