Let's get started. Given we have ```Node```, install ```Cordova```, ```Ionic``` as global modules.

```bash
$ npm install -g cordova
```


```bash
$ npm install -g ionic
```

Let's see what ```ionic``` has to say. Run it.

```bash
$ ionic
```

Let's create a ```blank``` project. 

```bash
$ ionic start HelloIonic blank
```

This should create a blank project from the ```blank``` template.

Awesome! I don't know what happened. Automagically, a folder called ```HelloIonic``` has been created.
And there are a lot of files in this folder.

First we need to add a platform to run on.

```bash
$ ionic platform add android
```

Boom! I get an error.

```Current working directory is not a Cordova based project.```

I need to ```cd``` into the folder that just got created.
```bash
$ cd HelloIonic
```

Again,

```bash
$ ionic platform add android
```

OMG! Another error.