With the [ionic cli](), we can quickly bootstrap and get a working ionic application in place, which we can then modify according to our needs.

The `start` command of the ionic cli enables us to do this. To know what options we can provide start with ie; how to interact with the start command, we can seek help.

```sh
$ ionic help start
  _             _
 (_)           (_)
  _  ___  _ __  _  ___
 | |/ _ \| '_ \| |/ __|
 | | (_) | | | | | (__
 |_|\___/|_| |_|_|\___|  CLI v1.7.6

=======================

start [options] <PATH> [template] .............  Starts a new Ionic project in the specified PATH
                                                 [options] any flags for the command
                                                 <PATH> directory for the new project
                                                 [template] Starter templates can either come from a named template,
                                                            (ex: tabs, sidemenu, blank),
                                                            a Github repo, a Codepen url, or a local directory.
                                                            Codepen url, ex: http://codepen.io/ionic/pen/odqCz
                                                            Defaults to Ionic "tabs" starter template
      [--appname|-a]  .........................  Human readable name for the app (Use quotes around the name)
      [--id|-i]  ..............................  Package name for <widget id> config, ex: com.mycompany.myapp
      [--no-cordova|-w]  ......................  Create a basic structure without Cordova requirements
      [--sass|-s]  ............................  Setup the project to use Sass CSS precompiling
      [--list|-l]  ............................  List starter templates available
      [--io-app-id]  ..........................  The Ionic.io app ID to use
      [--template|-t]  ........................  Project starter template
      [--zip-file|-z]  ........................  URL to download zipfile for starter template
``` 

So, looks like everything is optional. But simply running the `ionic` start command throws an error.

```sh
$ ionic start

Invalid command (CLI v1.7.6)

Your system information:

Cordova CLI: 5.3.3
Gulp version:  CLI version 3.9.0
Gulp local:
Ionic CLI Version: 1.7.6
Ionic App Lib Version: 0.6.2
OS: Windows 7 SP1
Node Version: v0.12.7
```

The thing is, we at least need to provide an app name.

```sh
$ ionic start todo
$ ionic start todo
Creating Ionic app in folder c:\sameeri\ionic\todo based on tabs project
Downloading: https://github.com/driftyco/ionic-app-base/archive/master.zip
[=============================]  100%  0.0s
Downloading: https://github.com/driftyco/ionic-starter-tabs/archive/master.zip
[=============================]  100%  0.0s
Updated the hooks directory to have execute permissions
Update Config.xml
Initializing cordova project

Your Ionic project is ready to go! Some quick tips:

 * cd into your project: $ cd todo

 * Setup this project to use Sass: ionic setup sass

 * Develop in the browser with live reload: ionic serve

 * Add a platform (ios or Android): ionic platform add ios [android]
   Note: iOS development requires OS X currently
   See the Android Platform Guide for full Android installation instructions:
   https://cordova.apache.org/docs/en/edge/guide_platforms_android_index.md.html

 * Build your app: ionic build <PLATFORM>

 * Simulate your app: ionic emulate <PLATFORM>

 * Run your app on a device: ionic run <PLATFORM>

 * Package an app using Ionic package service: ionic package <MODE> <PLATFORM>

For more help use ionic --help or ionic docs

Visit the Ionic docs: http://ionicframework.com/docs


New! Add push notifications to your Ionic app with Ionic Push (alpha)!
https://apps.ionic.io/signup
+---------------------------------------------------------+
+ New Ionic Updates for January 2016
+
+ The View App just landed. Preview your apps on any device
+ http://view.ionic.io
+
+ Invite anyone to preview and test your app
+ ionic share EMAIL
+
+ Generate splash screens and icons with ionic resource
+ http://ionicframework.com/blog/automating-icons-and-splash-screens/
+
+---------------------------------------------------------+
```

The start command kicks off and fetches a `templated` project. 

#### Application starter templates

To start a project, you need to base it off a `starter template`.

The `default` starter template is `tabs`.

To know what kinds of starter templates are available, we can use the `ionic templates` command.

```sh
$ ionic templates

Downloading Starter Templates - http://code.ionicframework.com/content/starter-templates.json
Ionic Starter templates

blank ................ A blank starter project for Ionic
complex-list ......... A complex list starter template
maps ................. An Ionic starter project using Google Maps and a side menu
salesforce ........... A starter project for Ionic and Salesforce
sidemenu ............. A starting project for Ionic using a side menu with navigation in the content area
tabs ................. A starting project for Ionic using a simple tabbed interface
```

The `templates` command lists an available set of starter templates. That is all.

```sh
$ ionic help templates
  _             _
 (_)           (_)
  _  ___  _ __  _  ___
 | |/ _ \| '_ \| |/ __|
 | | (_) | | | | | (__
 |_|\___/|_| |_|_|\___|  CLI v1.7.6

=======================

templates .....................................  List available Ionic starter templates
```

So to bootstrap a project, we can specify what starter template we want to base our project off.

So let's say for example, your application is map based, you need to work with `Google maps`, then you can use the
`maps` template.

```sh
$ ionic start mymapsapp maps
$ ionic start my-maps-app maps
Creating Ionic app in folder c:\sameeri\ionic\my-maps-app based on maps project
Downloading: https://github.com/driftyco/ionic-app-base/archive/master.zip
[=============================]  100%  0.0s
Downloading: https://github.com/driftyco/ionic-starter-maps/archive/master.zip
[=============================]  100%  0.0s
Updated the hooks directory to have execute permissions
Update Config.xml
Initializing cordova project

Your Ionic project is ready to go! Some quick tips:

 * cd into your project: $ cd my-maps-app

 * Setup this project to use Sass: ionic setup sass

 * Develop in the browser with live reload: ionic serve

 * Add a platform (ios or Android): ionic platform add ios [android]
   Note: iOS development requires OS X currently
   See the Android Platform Guide for full Android installation instructions:
   https://cordova.apache.org/docs/en/edge/guide_platforms_android_index.md.html

 * Build your app: ionic build <PLATFORM>

 * Simulate your app: ionic emulate <PLATFORM>

 * Run your app on a device: ionic run <PLATFORM>

 * Package an app using Ionic package service: ionic package <MODE> <PLATFORM>

For more help use ionic --help or ionic docs

Visit the Ionic docs: http://ionicframework.com/docs


New! Add push notifications to your Ionic app with Ionic Push (alpha)!
https://apps.ionic.io/signup
+---------------------------------------------------------+
+ New Ionic Updates for January 2016
+
+ The View App just landed. Preview your apps on any device
+ http://view.ionic.io
+
+ Invite anyone to preview and test your app
+ ionic share EMAIL
+
+ Generate splash screens and icons with ionic resource
+ http://ionicframework.com/blog/automating-icons-and-splash-screens/
+
+---------------------------------------------------------+

```

The ionic cli pulls the necessary starter template from a `source(such as github}` and prepares an application for us.

