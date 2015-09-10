# Generator-M(-Ionic): HTML5 mobile app development evolved
Almost a year ago, ditching development of our own mobile framework lead to the genesis of [Generator-M](https://github.com/mwaylabs/generator-m) - our advanced open-source generator for HTML5 mobile apps. Since then it's been receiving increasing support from the community and we are enjoying it very much to see it grow. Today we're announcing a new feature-packed version `1.3.0` and a new name for the project: namely [Generator-M-Ionic](https://github.com/mwaylabs/generator-m-ionic). Find out why we think the new name better reflects the direction our generator is heading into and why it should be your (not just our) first choice for professional HTML5 mobile app development with Ionic.

## What's the generator?
If you are new to developing with the generator or the concept of generators itself, the following paragraph should give you a good introduction.

Being entirely built with [node.js](https://nodejs.org/en/) the generator plugs together a HTML5 mobile development stack using all the great open source technologies of the web ecosystem. These are used worldwide to successfully build high-quality software. [Yeoman](http://yeoman.io/) is used to scaffold your app (used by all generators), [Gulp](http://gulpjs.com/) to run a huge variety of development, testing, build and integration tasks, [Bower](http://bower.io/) manages frontend dependencies, [Sass](http://sass-lang.com/) gives superpowers to your CSS and finally [AngularJS](https://angularjs.org/) is the JavaScript MV*-framework of choice. On top of that the generator adds the following technologies to leverage mobile development: [Cordova](http://cordova.apache.org/) granting access to native mobile features via JavaScript and the [Ionic Framework](http://ionicframework.com/) providing mobile capabilities by closing the gap between AngularJS, Cordova and Sass/CSS.

To get going with Generator-M-Ionic, the project's [Readme](https://github.com/mwaylabs/generator-m-ionic) should get you started.

## Where are we coming from?
Before we get into the details of the new release and the renaming of Generator-M to Generator-M-Ionic let's have a quick review of the generator's history and make sure we all know what we're talking about.

After silently developing the first couple of version of Generator-M mainly as an internal tool, we decided that it is time to publish the first stable major release, version `1.0.0`, earlier this year. Thus giving back to the community our business depends on. Along the lines of these events we summarized all the developments that lead to the initiation of Generator-M in this [blog post](http://blog.mwaysolutions.com/2015/03/26/generator-m-the-state-of-html5-mobile-app-development-at-m-way/) from March 2015.

Besides profiting ourselves from the more express development workflow the generator endorses, in passing we also realized it made us more valuable contributors to the open source community. In turn, this not just made us better developers but also more attractive and successful as a company. Embracing what's already there and building on top of that, made us more powerful and efficient rather than letting us fall prey to  *yet another framework syndrome (YAFS)* and a culture of *not invented here (NIH)* with which we were finding ourselves reinventing the wheel on various occasions. A great article on why you should rather contribute than to reinvent was published on [medium](https://medium.com/@tastejs/yet-another-framework-syndrome-yafs-cf5f694ee070) by Addy Osmani, Sindre Sorhus, Pascal Hartig, Stephen Sawchuk and Colin Eberhardt. If you haven't read it, I highly recommend it!

This philosophy still is a driving factor in the development of the generator and impacts each and every one of our decisions on that matter. You'll see how, when we are comparing our generator too some of the alternatives which are out there, later.

## Where are we now?
Since the release of version `1.0.0` we've been able to gain a lot of new insights through  feedback from the community and by heavily working with Generator-M ourselves. All this valuable experience shaped the development of the generator and besides giving it more features, added to a more and more concise and professional workflow.

### Generator-M-Ionic
In the course of this, we came to the conclusion that while initially we were not sure about the [Ionic framework](http://ionicframework.com/) being our mobile framework of choice for long enough to brand our generator after it, we now more than are. Ionic is definitely here to stay, having received a second round of a [serious $2.6 million funding](http://techcrunch.com/2015/03/30/drifty-grabs-2-6-million-to-turn-web-developers-into-mobile-app-makers/) earlier this year. Of course there are other interesting choices for mobile HTML5 development for example [React Native](https://facebook.github.io/react-native/) which is being developed by Facebook and built on top of [React](http://facebook.github.io/react/) instead of AngularJS. However our [company's strategy](http://blog.mwaysolutions.com/2015/04/10/the-future-of-angular/) in regards to AngularJS is speaking a clear language. Moreover the community that has built around the generator and its code base now are so tightly and carefully integrated with AngularJS and Ionic that we would rather create a new generator than to force a new technology on this one. Needless to say we are always keeping our minds open for new tech and have our eyes closely on the market, we even may embrace React or a different strategy in the long run, but for this generator the era of rapid and hasty changes is over. Instead, we are closing that door in order to make this generator a more stable and reliable companion for you! Focused on mobile app development with on AngularJS and Ionic.

We think this is a commitment worthy of a name-change, so without any  further ado, Generator-M from now on is officially called:

\* **drumrolls** \*

Generator-M-Ionic

\* **confetti** \*

Perhaps, this is a good moment to point out why we are so proud of Generator-M-Ionic in general and in particular its version `1.3.0`. And incidentally why you should start using it for your HTML5 mobile app development.

Version `1.3.0` brought substantial improvements, for a full list refer to the [release notes](https://github.com/mwaylabs/generator-m/releases). Besides that, here's a general overhaul of why we think, Generator-M-Ionic is the best tool for HTML5 mobile app development:

1. builds up your whole development stack in no time
  - once set up, two commands suffice and you have a working app running on your phone or browser
  - type `yo m` and `gulp watch` to run in the browser
  - for a quick first impression check out our [demo repository](https://github.com/mwaylabs/generator-m-demo)
1. plugs together all the great and established web dev technologies
  - introduces you to the ecosystem and enables you to use it (instead of hiding it from you, more on that later)
1. maintained by us and we use it every day, so it's not going to disappear. Thus:
  - stays up to date with the most recent developments of the ecosystem - check out our [dependencies](https://david-dm.org/mwaylabs/generator-m)!
  - we pay close attention to quality and the generator is extensively [tested](https://github.com/mwaylabs/generator-m/tree/master/test) with [mocha](https://mochajs.org/) and has [97% code coverage](https://coveralls.io/github/mwaylabs/generator-m) while adhering to our [ESLint](http://eslint.org/) JavaScript [style checks](https://github.com/mwaylabs/generator-m/blob/master/.eslintrc)
  - since we use it as a production tool, you don't have to fear hasty and uneducated changes, while we do try to keep up with the latest development, we only do so if there's a good reason and after having thoroughly considered the change. For example our latest release made a switch from other technologies to [ESLint](http://eslint.org/) and [Browsersync](http://www.browsersync.io/) but there are [good reasons](https://github.com/mwaylabs/generator-m/releases) for it and the upgrade cost is marginal
1. has a growing and active community and user base
  - earlier this week we reached [more than 800 downloads](https://github.com/mwaylabs/generator-m#generator-m) in the last month via [npm](https://www.npmjs.com/)
  - there's a growing number of contributions in issues, discussions and pull requests
  - in an average two weeks, the repository has roughly 400 visitors and about 2,800 views
  - Github stars? - [See for yourself](https://github.com/mwaylabs/generator-m/stargazers).
  - granted, this is not where we imagine, but we focused on making our generator great before we now start making it more visible
1. increasingly better documentation, guides and beginner tutorials (we're working on this too!)
  - check out our new [guides](https://github.com/mwaylabs/generator-m#guides)
2. provides a very elaborate and professional workflow from start to finish
  - efficient development tools ensure painless coding, configuring and building: [livereloading in the browser](https://github.com/mwaylabs/generator-m#get-started), [a series of subgenerators](https://github.com/mwaylabs/generator-m#sub-generators) and  [a powerful collection of gulp tasks](https://github.com/mwaylabs/generator-m#more-gulp-tasks) with JavaScript, CSS and image minification, source-mapping and a lot of other great stuff
  - a featureful [testing workflow](https://github.com/mwaylabs/generator-m#testing) with [Karma](http://karma-runner.github.io/), [Protractor](https://angular.github.io/protractor/#/) and [code style checks with ESLint](https://github.com/mwaylabs/generator-m/blob/master/docs/guides/eslint.md)
  - a fine-tuned integration with [Git](https://git-scm.com/) version control lays out the foundation for professional development. Learn how, in the Generator-M-Ionic's [Readme](https://github.com/mwaylabs/generator-m#git-integration), or check out why you should use it in this fantastic [Git blog series](http://blog.mwaysolutions.com/2015/07/16/a-short-introduction-to-git/) written by one of my colleagues which was even featured on [smashing magazine](http://www.smashingmagazine.com/2015/08/web-development-reading-list-100/#tools)
1. last but definitely not least: delivers seasoned and established tools for building your apps in complex continuous integration processes:
  - create different [configurable environments](https://github.com/mwaylabs/generator-m#gulp-environment) for production, testing or other environments
  - fully flexible process of integrating [app icons and splash screens](https://github.com/mwaylabs/generator-m/blob/master/docs/guides/icons_splash_screens.md)
  - a [guide](https://github.com/mwaylabs/generator-m/blob/master/docs/guides/programmatically_change_configxml.md) on how to building different configurations of your apps in a continuous integration environment with `gulp config` and `buildVars`

That's it! - Still hungry? So are we!

## Where are we heading?
We still have many more [features and ideas](https://github.com/mwaylabs/generator-m/labels/feature) in the pipeline. A lot of [version 1.4](https://github.com/mwaylabs/generator-m/milestones/1.4.0), which will be the next release is about making the generator more accessible. We'll spawn a lot of documentation, guides and tutorials for that matter. Long-term, the support for [ES6](https://github.com/lukehoban/es6features) and [Angular 2](https://angular.io/) and [Ionic 2](http://blog.ionic.io/angular-2-ionic/) respectively are going to be big changes but both of these are probably not going to become relevant before the end of the year.

## Why not use something else?
At this point, where we try to strengthen Generator-M-Ionic's popularity and user base, it was important to ask ourselves what its UVP (unique value proposition) is, especially in comparison to the two most popular other tools out there: the [Ionic CLI](http://ionicframework.com/getting-started/) and the [generator-ionic](https://github.com/diegonetto/generator-ionic). The former is being developed by Ionic and is a great tool for beginners, but we got stuck on many occasion when we tried to integrate the CLI in our professional workflow. The latter was released by an open source member and it quickly grew immensely popular, however it [hasn't been maintained in over 5 months](https://github.com/diegonetto/generator-ionic/commits/master) (as of the writing of this article) and thus its dependencies are [heavily outdated](https://github.com/diegonetto/generator-ionic/blob/master/package.json#L30) and development came to a complete halt. Issues and pull requests are piling up, but nothing seems to happen.

This comparison may get a little technical but I'll keep it as brief as possible.

One of the reasons we started development of Generator-M in the first place was that we felt [Ionic CLI](http://ionicframework.com/getting-started/) was adding too much magic, effectively hiding the whole ecosystem behind a rainbowy cloud. Granted, this makes things easier to begin with, but also keeps you from taking your development to the next level once you mastered the basics. You'll depend on that rainbowy cloud which has limited capabilities. Don't get me wrong. The Ionic CLI is a powerful tool for beginners and thus definitely serves its purpose. It just doesn't meet our demands for professional software development. Let me explain:

For instance the Ionic CLI provides commands to manage Cordova platforms for which you want to develop (iOS, Android, Windows, ...) and their plugins. However there's already a perfectly fine tool that already does just that: the [Cordova CLI](https://cordova.apache.org/docs/en/edge/guide_cli_index.md.html#The%20Command-Line%20Interface) and it is maintained by Cordova so its features are always in sync with the latest Cordova developments.

Awesome!

But in case you are using the Ionic CLI you'll have to wait until they provide new features (in case they do so at all). In fact you might not even know they exist because thanks to the Ionic CLI you may not even have heard of Cordova, although under the hood they heavily depend on it. An occasion where being dependent on the Ionic CLI was unacceptable for us is the following: have you ever tried maintaining your Ionic projects with Git? - It's a nightmare!  You'll have to check in all the 3rd party code of the Cordova platforms and plugins unnecessarily bloating your repository and making your development process error-prone:

We've had developers manipulating 3rd party code in our repositories as quick-fixes. Why? - Because they could. A vicious circle began. We had an intense fear of updating Cordova or platform versions, because this would ultimately break our apps, since all these "quick-fixes" were gone with the wind, once the update was done. Since commit histories were a mess because of all the library code that was in the repository, it was extremely hard to reproduce those "fixes". As a result, we rarely updated Cordova versions in our projects which eventually meant our projects would run on outdated and even vulnerable code.

No thank you!

The Cordova CLI on the other hand has a solution for this. It introduced support for managing your platform and plugin dependencies in version `5.0.0` using the `cordova prepare` command. This command installs all your dependencies, so you don't have to check them in anymore. In our eyes, this lays out a foundation for a much cleaner and more professional software development process.

That's why our generator enables you to use the Cordova CLI itself rather than reinventing what's already there and even restricting your capabilities in doing so! As a result all of our projects now can easily be updated to the latest Cordova versions. It's usually just plug and play. How great is that?

With the Ionic CLI, you are stuck at checking in your 3rd party code or you'll have to build a custom solution (in fact that's what we did for the generator before Cordova 5.0 was released). But why, when the Cordova CLI already provides this feature?

So what about [generator-ionic](https://github.com/diegonetto/generator-ionic)? Since it hasn't been maintained in a while it still runs on Cordova 4.2 and therefore also misses this so utterly important feature of managing your dependencies with the Cordova CLI. Too bad.

Another good example of that rainbowy Ionic CLI cloud standing between you and a more educated version of yourself is live-reloading in the browser. The Ionic CLI provides that capability, but instead of educating you how it's done -most projects use Gulp to perform tasks like these, and so does our Generator and in fact so does the Ionic CLI under the hood- it wraps that capability behind its CLI. Effectively, teaching you nothing about Gulp and how awesome it is. And that's a pity because with Gulp you can build easily build scripts to develop, test and build your apps according to your needs.

Again there's nothing fundamentally wrong about that, it rather is a question of your priorities and how far you want to take HTML5 mobile app development. At M-Way we are dedicated to professional and integrated workflows, that's why we started Generator-M-Ionic in the first place.

The list of reasons is much longer, but I don't want to bore you with the details. The fact is that today, we are already building apps in a complex continuous integration process and this process is refined on a daily basis. The foundation for that is Generator-M-Ionic. We wanted to build a tool that allows us to quickly prototype demos for customers but would also grant a seamless transition once this prototype evolved into a complex and large-scale scenario with multiple apps for different customers, brands, production and testing environments.

And with Generator-M-Ionic, we did just that.

So why should you use it? Because you can benefit from all that experience, for free, today. And in case you're not in sync with any of the decisions we made or will make down the road: the repository is actively maintained and if you are dedicated to get something useful upstream, you can create an issue and we are happy to help you in doing so.

No problem.

In that sense: get your hands dirty with Generator-M-Ionic, if you haven't done so already and let us know what you think of it!

Happy coding!  
With [Generator-M-Ionic](https://github.com/mwaylabs/generator-m) of course! :)
