This page has initially been drafted to support [a workshop event for Ionic 2](http://www.meetup.com/bkkhack/events/233662159/), but you may find it interesting for a hack night as well.

## Developing with [Ionic Framework] ##

Ionic is a framework and set of tools for building hybrid mobile apps for the major platforms utilizing native features, leveraging familiar web technologies. Here we cover how to get a development environment set up for Ionic 2, the next generation of the SDK built upon Angular 2.

### What You'll Need – Browser-based Development ###

The [Ionic installation documentation][1] should be considered the authoritative source of information, but we provide some expanded info here. You can go a long way developing an Ionic app with only a browser, before ever needing additional tools for native platform builds, so we'll start with that:

1. Node.js, which includes the npm package manager. Ionic docs recommend Node version 5, [which you can get here][2], though any version from 4.x and up should work if more conveniently available from your OS package manager.
1. The `ionic` command line tool, which you can install as an npm package after you've installed Node:

        $ npm install -g ionic@beta
1. You can use practically any text editor you prefer—Atom, Sublime, Vim, whatever—Ionic builds are driven primarily by the command line tool and no particular IDE is needed. Ionic 2 apps are usually written with [TypeScript](http://www.typescriptlang.org/) so you may wish to set up your editor with plugins for TypeScript support. Because of Microsoft's backing of TypeScript, Visual Studio Code has many features for the language that you may like if you're a fan of VSC.

#### OS-specific Instructions ####

##### Mac OS X #####

As a developer working on a Mac, you're probably familiar with [Homebrew](http://brew.sh/), and it is recommended for making things easy:

    $ brew install node
    $ npm install -g ionic@beta

Done. You may need [Xcode] at this stage, and you will certainly need it if you want to build your app for iOS and develop with native Apple device features (more about this below).

You can also get a Mac `.pkg` installer from [the Node.js downloads page][node downloads] if you don't use Homebrew or prefer the installer for some reason.

##### Linux #####

You'll most likely prefer to install Node through your distribution's package manager. Check [the official docs for Linux packages](https://nodejs.org/en/download/package-manager/) to find instructions and recommended package repositories for your distro.

##### Windows #####

Get the Node.js installer package from [the Node.js downloads page][node downloads] and run the installer. Accept the defaults in the installer to install `npm` and modify your `PATH`. The `node` and `npm` commands should then be available at the Windows command prompt.

[node downloads]: https://nodejs.org/en/download/

### What You'll Need – Native Features and Testing on Devices or Simulators ###

To develop with platform-native features in your app and to test on real devices or simulators, you'll need some additional components, namely the platform SDKs. The `ionic` CLI often wraps these so you can use them more conveniently, but you need to have them installed.

One component is needed for any of the device platforms, Cordova:

    $ npm install -g cordova

#### Building for iOS ####

You'll need a Mac and [Xcode]. Then:

    $ ionic platform add ios
    $ ionic emulate ios

This should run your app in the iOS emulator.

#### Building for Android ####

You will need [the Android SDK](https://developer.android.com/studio/index.html). Note that you do **not** need the complete Android *Studio* if you don't want it (the IntelliJ-based IDE), you can scroll to the bottom of the download page to find the section "Get just the command line tools" and install only the SDK.

If you're on a Mac using Homebrew, it's especially convenient to use:

    $ brew install android-sdk

Now for Ionic:

    $ ionic platform add android
    $ ionic run android

This should run your app in the emulator. You may need to install a system image first, which you can do from the GUI launched by the `android` CLI command after installing the SDK.

Ionic recommends the [Genymotion](https://www.genymotion.com/) emulator, a third-party commercial tool that is much faster than the standard Android SDK emulator. There is a free developer version available that you can try, though it has many limitations. The choice is up to you, and Ionic should launch whichever one you have installed.

#### Building for Universal Windows Platform ####

This is supported by Ionic 2, but it's poorly documented so far and we haven't tried it. Can you help with this section?

### Make Something ###

That's it for development environment setup, carry on with [the tutorial](http://ionicframework.com/docs/v2/getting-started/tutorial/) to learn how to build apps!

[Ionic Framework]: http://ionicframework.com/
[Xcode]: https://developer.apple.com/xcode/
[1]: http://ionicframework.com/docs/v2/getting-started/installation/
[2]: https://nodejs.org/dist/latest-v5.x/