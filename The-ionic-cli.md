Saibaba Vinayakaya namaha!
------- -----------------

When you install [ionic](https://www.npmjs.com/package/ionic) through npm, you get a powerful command line utility that enables you to develop hybrid mobile applications seamlessly. Developing a mobile application has a totally different lifecycle than a traditional desktop application or a web application. And ionic facilitates in each step of our mobile app. development lifecycle.

`ionic` should be installed at the global level.

```sh
$ npm install -g
```
Now, we should be able to interact with the ionic cli from anywhere.

Simply running ionic, gives us a comprehensive list of what commands can be executed.

```sh
$ ionic
  _             _
 (_)           (_)
  _  ___  _ __  _  ___
 | |/ _ \| '_ \| |/ __|
 | | (_) | | | | | (__
 |_|\___/|_| |_|_|\___|  CLI v1.7.6

Usage: ionic task args

=======================

Available tasks: (use --help or -h for more info)

   start  ..........  Starts a new Ionic project in the specified PATH
   serve  ..........  Start a local development server for app dev/testing
   platform  .......  Add platform target for building an Ionic app
   run  ............  Run an Ionic project on a connected device
   emulate  ........  Emulate an Ionic project on a simulator or emulator
   build  ..........  Locally build an Ionic project for a given platform
   plugin  .........  Add a Cordova plugin
   resources  ......  Automatically create icon and splash screen resources (beta)
                      Put your images in the ./resources directory, named splash or icon.
                      Accepted file types are .png, .ai, and .psd.
                      Icons should be 192x192 px without rounded corners.
                      Splashscreens should be 2208x2208 px, with the image centered in the middle.

   upload  .........  Upload an app to your Ionic account
   share  ..........  Share an app with a client, co-worker, friend, or customer
   lib  ............  Gets Ionic library version or updates the Ionic library
   setup  ..........  Configure the project with a build tool (beta)
   io  .............  Integrate your app with the ionic.io platform services (alpha)
   security  .......  Store your app's credentials for the Ionic Platform (alpha)
   push  ...........  Upload APNS and GCM credentials to Ionic Push (alpha)
   package  ........  Use Ionic Package to build your app (alpha)
   config  .........  Set configuration variables for your ionic app (alpha)
   browser  ........  Add another browser for a platform (beta)
   service  ........  Add an Ionic service package and install any required plugins
   add  ............  Add an Ion, bower component, or addon to the project
   remove  .........  Remove an Ion, bower component, or addon from the project
   list  ...........  List Ions, bower components, or addons in the project
   ions  ...........  List available ions to add to your project
   templates  ......  List available Ionic starter templates
   info  ...........  List information about the users runtime environment
   help  ...........  Provides help for a certain command
   link  ...........  Sets your Ionic App ID for your project
   hooks  ..........  Manage your Ionic Cordova hooks
   state  ..........  Saves or restores state of your Ionic Application using the package.json file
   docs  ...........  Opens up the documentation for Ionic
```

The above list is specific to [ionic v 1.7](https://github.com/driftyco/ionic-cli/releases/tag/1.7.6) and may change in the future.

To know ionic's version, use the `-v` or `--version` flag/switch.

```sh
$ ionic -v
1.7.6
$ ionic --version
1.7.6
```
Help can be obtained via the `-h` or `--help` switch. Also ionic provides a command called `help` and you can invoke the  command as `ionic help`. All the three options achieve the same results.

```sh
$ ionic -h
$ ionic --help
$ ionic help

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

serve [options] ...............................  Start a local development server for app dev/testing
      [--consolelogs|-c]  .....................  Print app console logs to Ionic CLI
      [--serverlogs|-s]  ......................  Print dev server logs to Ionic CLI
      [--port|-p]  ............................  Dev server HTTP port (8100 default)
      [--livereload-port|-r]  .................  Live Reload port (35729 default)
      [--nobrowser|-b]  .......................  Disable launching a browser
      [--nolivereload|-d]  ....................  Do not start live reload
      [--noproxy|-x]  .........................  Do not add proxies
      [--address]  ............................  Use specific address or return with failure
      [--all|-a]  .............................  Have the server listen on all addresses (0.0.0.0)
      [--browser|-w]  .........................  Specifies the browser to use (safari, firefox, chrome)
      [--browseroption|-o]  ...................  Specifies a path to open to (/#/tab/dash)
      [--lab|-l]  .............................  Test your apps on multiple screen sizes and platform types
      [--nogulp]  .............................  Disable running gulp during serve
      [--platform|-t]  ........................  Start serve with a specific platform (ios/android)

platform [options] <PLATFORM> .................  Add platform target for building an Ionic app
         [--noresources|-r]  ..................  Do not add default Ionic icons and splash screen resources
         [--nosave|-e]  .......................  Do not save the platform to the package.json file

run [options] <PLATFORM> ......................  Run an Ionic project on a connected device
    [--livereload|-l]  ........................  Live reload app dev files from the device (beta)
    [--port|-p]  ..............................  Dev server HTTP port (8100 default, livereload req.)
    [--livereload-port|-r]  ...................  Live Reload port (35729 default, livereload req.)
    [--consolelogs|-c]  .......................  Print app console logs to Ionic CLI (livereload req.)
    [--serverlogs|-s]  ........................  Print dev server logs to Ionic CLI (livereload req.)
    [--debug|--release]  ......................
    [--device|--emulator|--target=FOO]

emulate [options] <PLATFORM> ..................  Emulate an Ionic project on a simulator or emulator
        [--livereload|-l]  ....................  Live reload app dev files from the device (beta)
        [--port|-p]  ..........................  Dev server HTTP port (8100 default, livereload req.)
        [--livereload-port|-r]  ...............  Live Reload port (35729 default, livereload req.)
        [--consolelogs|-c]  ...................  Print app console logs to Ionic CLI (livereload req.)
        [--serverlogs|-s]  ....................  Print dev server logs to Ionic CLI (livereload req.)
        [--debug|--release]  ..................
        [--device|--emulator|--target=FOO]

build [options] <PLATFORM> ....................  Locally build an Ionic project for a given platform
      [--nohooks|-n]  .........................  Do not add default Ionic hooks for Cordova

plugin add [options] <SPEC> ...................  Add a Cordova plugin
                                                 <SPEC> Can be a plugin ID, a local path, or a git URL.
       [--searchpath <directory>]  ............  When looking up plugins by ID, look in this directory
                                                 and subdirectories first for the plugin before
                                                 looking it up in the registry.
       [--nosave|-e]  .........................  Do not save the plugin to the package.json file

resources .....................................  Automatically create icon and splash screen resources (beta)
                      Put your images in the ./resources directory, named splash or icon.
                      Accepted file types are .png, .ai, and .psd.
                      Icons should be 192x192 px without rounded corners.
                      Splashscreens should be 2208x2208 px, with the image centered in the middle.

          [--icon|-i]  ........................  Generate icon resources
          [--splash|-s]  ......................  Generate splash screen resources

upload ........................................  Upload an app to your Ionic account
       [--email|-e]  ..........................  Ionic account email
       [--password|-p]  .......................  Ionic account password
       [--note]  ..............................  The note to signify the upload
       [--deploy <channel_tag>]  ..............  Deploys the upload to the given channel. Defaults to the Dev channel

share <EMAIL> .................................  Share an app with a client, co-worker, friend, or customer
                                                 <EMAIL> The email to share the app with

lib [options] [update] ........................  Gets Ionic library version or updates the Ionic library
                                                 [update] Updates the Ionic Framework in www/lib/ionic
    [--version|-v]  ...........................  Specific Ionic version
                                                 Otherwise it defaults to the latest version

setup [sass] ..................................  Configure the project with a build tool (beta)
                                                 [sass] Setup the project to use Sass CSS precompiling

io <command> ..................................  Integrate your app with the ionic.io platform services (alpha)
                                                 <command> init

security <command> [options] ..................  Store your app's credentials for the Ionic Platform (alpha)
                                                 <command> profiles list, profiles add "<name>", credentials android, or credentials ios
         [--profile <tag>]  ...................  (credentials <platform>) Specify the profile on which these credentials are saved
         [--keystore|-s <path>]  ..............  (credentials android) Specify the location of your keystore file
         [--keystore-password|-p <password>]  .  (credentials android) Specify your keystore password (exclude for prompt)
         [--key-alias|-k <alias>]  ............  (credentials android) Specify your key alias for this app
         [--key-password|-w <password>]  ......  (credentials android) Specify your key password for this app (exclude for prompt)
         [--cert|-c <path>]  ..................  (credentials ios) Specify the location of your .p12 file
         [--cert-password|-p <password>]  .....  (credentials ios) Specify your certificate password (exclude for prompt)
         [--provisioning-profile|-r <path>]  ..  (credentials ios) Specify the location of your .mobileprovision file

push ..........................................  Upload APNS and GCM credentials to Ionic Push (alpha)
     [--ios-dev-cert]  ........................  Upload your development .p12 file to Ionic Push
     [--ios-prod-cert]  .......................  Upload your production .p12 file to Ionic Push
     [--production-mode=y,n]  .................  Tell Ionic Push to use production (y) or sandbox (n) APNS servers
     [--google-api-key <your-gcm-api-key>]  ...  Set your app's GCM API key on Ionic Push

package <command> [options] ...................  Use Ionic Package to build your app (alpha)
                                                 <command> build android, build ios, list, info, or download
        [--release]  ..........................  (build <platform>) Mark this build as a release
        [--profile|-p <tag>]  .................  (build <platform>) Specify the Security Profile to use with this build
        [--destination|-d <path>]  ............  (download) Specify the destination directory to download your packaged app.

config <command> [key] [value] ................  Set configuration variables for your ionic app (alpha)
                                                 <command> set, unset, build, or info
                                                 [key] The key to set
                                                 [value] The value to set

browser <command> [browser] ...................  Add another browser for a platform (beta)
                                                 <command> "add remove rm info versions upgrade list ls revert"
                                                 [browser] The browser you wish to add or remove (Crosswalk)
        [--nosave|-n]  ........................  Do not save the platforms and plugins to the package.json file

service add [options] <SPEC> ..................  Add an Ionic service package and install any required plugins
                                                 <SPEC> Can be a service name or a git url

add [name] ....................................  Add an Ion, bower component, or addon to the project
                                                 [name] The name of the ion, bower component, or addon you wish to install

remove [name] .................................  Remove an Ion, bower component, or addon from the project
                                                 [name] The name of the Ion, bower component, or addon you wish to remove

list ..........................................  List Ions, bower components, or addons in the project

ions ..........................................  List available ions to add to your project

templates .....................................  List available Ionic starter templates

info ..........................................  List information about the users runtime environment

help [command] ................................  Provides help for a certain command
                                                 [command] The command you desire help with

link [appId] ..................................  Sets your Ionic App ID for your project
                                                 [appId] The app ID you wish to set for this project
     [--reset|-r]  ............................  This will reset the Ionic App ID

hooks [add|remove|permissions|perm] ...........  Manage your Ionic Cordova hooks
                                                 [add|remove|permissions|perm] Add, remove, or modify permissions on the default Ionic Cordova hooks

state <COMMAND> ...............................  Saves or restores state of your Ionic Application using the package.json file
                                                 <COMMAND> [ save | restore | clear | reset ]
      [save]  .................................  Save the platforms and plugins into package.json
      [restore]  ..............................  Restore the platforms and plugins from package.json
      [clear]  ................................  Clear the package.json of cordovaPlugins and cordovaPlatforms, as well as clear out the platforms and plugins folders
      [reset]  ................................  Clear out the platforms and plugins directories, and reinstall plugins and platforms
      [--plugins]  ............................  Only do operations with plugins
      [--platforms]  ..........................  Only do operations with platforms

docs <TOPIC> ..................................  Opens up the documentation for Ionic
                                                 <TOPIC> the topic to view help documentation for. Use "ls" to view all topics
```

Help for a specific command can be obtained by passing the command as an argument to help. For example, if you want to know more about the `start` command run `ionic help start`.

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

#### Categorizing the ionic commands

|command|category|
|-------|--------|
|start|App Development|
|serve|App Development|
|platform||
|run||
|emulate||
|build||
|plugin||
|resources||
|upload||
|share||
|lib||
|setup||
|io||
|security||
