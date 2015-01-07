# Before you start
Make sure you've read our [Mission Statement](https://github.com/mwaylabs/generator-m/wiki/Mission-Statement)!

# What's important to us

## Code is a team effort, talk to us!
Unless you're fixing a minor issue (typo, one-liner, small config, ...) **talk to us** before getting your hands dirty. We'd hate to see you investing a lot of time only to find out that you built something that we don't want or don't need.
The best way to get us aboard is the following:

1. have a good and precise **idea**
2. create an **issue** and briefly explain what you think
3. wait till we join the **discussion**
4. if we like what you're suggesting you (or somebody else) can start **implementing**
5. when all work is done, create a **pull-request** that is linked to your issue

## Need help, get help
If you're a new contributor or just having trouble getting some feature to work properly we're happy to point you in the right directions.

## Pull-requests
Once you issue a pull-request, we'll work with you until your changes can be merged

- briefly explain what you did and link issue
- create only a few and logical commits with brief and precise commit messages
- make only necessary changes, that belong to a specific issue. If you're working on several issues, create several pull-requests.
- write test whenever you can!

# Getting your hands dirty (the actual guide)

1. [fork](https://github.com/mwaylabs/generator-m/fork) our repository [ [github help](https://help.github.com/articles/fork-a-repo/) ]
1. clone your fork
1. navigate to your local clone
1. create an issue branch
1. run `gulp watch` which will automatically run your tests while you make changes
1. or run `npm test` to run the tests only one time

# more
Write a small guide that helps willing contributors to get started and deliver useful pull-requests:
touch on:

jscs
travis
tests
... Good example: localforage - https://github.com/mozilla/localForage/blob/master/CONTRIBUTING.md
related: #94 update strategy for bower / npm