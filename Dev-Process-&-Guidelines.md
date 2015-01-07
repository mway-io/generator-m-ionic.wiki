# What's important to us
Further good examples: https://github.com/yeoman/generator/releases
https://github.com/yeoman/generator/labels

- process:
  - idea -> issue -> discussion -> implementation -> pull-request
  - pull requests 
    - for non-trivial changes talk to us before you invest time, we're happy to point you in the right directions and discuss implementation details with you. This will help you to get your pull-request into the master quickly
    - please provide information on what you want to do
    - as few commits as possible
    - only necessary changes
    - test!
    - adhere to our coding guidelines and styleguides (jshint, jscs)
    - will work with you until they can be merged
  - inspiration
    - https://github.com/mozilla/localForage/blob/master/CONTRIBUTING.md
    - https://github.com/yeoman/yeoman/blob/master/contributing.md
- changelogs, roadmaps, proper versioning
  - good example: https://github.com/twbs/ratchet/releases 
- well defined process: github, issues - discussions, pull-requests
- team effort, dialog, discussions
- bring the best techniques together
- github issue categories - check out others - http://ngcordova.com/
  - topics: generator, cordova, gulp, quality assurance, documentation

## Keep it simple
keep everything as simple as possible to minimise maintenance and maximise stability (experimental features may be available in the future)

- remove unnecessary functionality (e.g #98)
- think about maintenance & impact before adding features (e.g #90, #80, #75) especially when it's hard to automate tests (gulp tasks for instance)
