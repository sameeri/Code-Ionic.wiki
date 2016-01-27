The `ionic start` command is highly valuable. It allows us to bootstrap our application and get on our way faster.
If you are doing one project, then it might not seem so obvious. However, if you are a team developing many applications, then starter templates, and project generators lift off the initial overhead of project setup and quickly bring you to the purpose of your life - writing application code.

We can definitely view the available ionic starter templates using the `ionic templates` command.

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

As we can see the list is obtained from a json file, from the ionic server.
Let's see what kind of information is available in this json file.

```sh
$ curl http://code.ionicframework.com/content/starter-templates.json
```

```json
{
  "total_count": "7",
  "incomplete_results": false,
  "items": [
    {
      "name": "ionic-starter-maps",
      "description": "An Ionic starter project using Google Maps and a side menu",
      "created_at": "2014-04-28T20:16:01Z",
      "updated_at": "2015-01-14T19:14:08Z",
      "pushed_at": "2014-09-03T07:20:28Z",
      "git_url": "git://github.com/driftyco/ionic-starter-maps.git"
    },
    {
      "name": "ionic-starter-tabs",
      "description": "A starting project for Ionic using a simple tabbed interface",
      "created_at": "2014-03-21T17:56:04Z",
      "updated_at": "2015-01-11T16:54:23Z",
      "pushed_at": "2014-12-29T21:09:20Z",
      "git_url": "git://github.com/driftyco/ionic-starter-tabs.git"
    },
    {
      "name": "ionic-starter-sidemenu",
      "description": "A starting project for Ionic using a side menu with navigation in the content area",
      "created_at": "2014-03-24T22:31:35Z",
      "updated_at": "2015-01-12T06:33:31Z",
      "pushed_at": "2014-12-15T20:47:21Z",
      "git_url": "git://github.com/driftyco/ionic-starter-sidemenu.git"
    },
    {
      "id": 17983811,
      "name": "ionic-starter-blank",
      "description": "A blank starter project for Ionic",
      "created_at": "2014-03-21T15:14:45Z",
      "updated_at": "2014-12-10T23:36:01Z",
      "pushed_at": "2014-05-14T15:26:21Z",
      "git_url": "git://github.com/driftyco/ionic-starter-blank.git"
    },
    {
      "id": 24473944,
      "name": "ionic-starter-salesforce",
      "description": "A starter project for Ionic and Salesforce",
      "created_at": "2014-09-25T20:22:13Z",
      "updated_at": "2015-01-06T10:08:01Z",
      "pushed_at": "2014-11-06T18:57:36Z",
      "git_url": "git://github.com/driftyco/ionic-starter-salesforce.git"
    },
    {
      "id": 27608851,
      "name": "ionic-starter-complex-list",
      "description": "A complex list starter template",
      "created_at": "2014-12-05T20:29:34Z",
      "updated_at": "2014-12-06T05:12:52Z",
      "pushed_at": "2014-12-05T20:29:34Z",
      "git_url": "git://github.com/driftyco/ionic-starter-complex-list.git"
    }
  ]
}
```

So, if ionic introduces a new template, they just update this file and voila.

The `templates` command 
 * Makes a `http` call to the server
 * Serves a part of the json. It just lists out the available templates by parsing the `name` (the name apparently uses a convention `ionic-starter-<template-name>`), and `description`. 
Nothing else. Simple.

However, the json has an interesting data point `git_url`.

Every starter template references a github repository.

So, to "guess" the role of the `start` command, it probably goes and gets a copy of this repository.

Lets check this out.

```sh
$ ionic start my-ionic-app blank
Creating Ionic app in folder c:\sameeri\ionic\my-ionic-app based on blank project
Downloading: https://github.com/driftyco/ionic-app-base/archive/master.zip
[=============================]  100%  0.0s
Downloading: https://github.com/driftyco/ionic-starter-blank/archive/master.zip
[=============================]  100%  0.0s
Updated the hooks directory to have execute permissions
Update Config.xml

Your Ionic project is ready to go! Some quick tips:
..
```

So, pretty much what we thought. Except that instead of doing a regular clone, it fetches a copy of the `master` using the `app/archive/master.zip` convention. 

So using the `start` command we can do three things with the `template` option.

* We can specify an `ionic starter template`
* We can specify a `github repository` using the `https` url scheme
* We can provide a `codepen link`

One might ask, well, what's the use of providing something of your own. The answer is `immense power`.
You can setup a starter template and setup your own/your team's `best practices`. 
You can setup `conventions`, `build process` and `choice of tools`.
You can basically provide an `organization` to your code and project.
And when you solve this problem once, you do not need to solve it over and over again.
You just refine it.

Well, that's `power`!

To do this, we can `clone` and base off our project from an already existing starter template and improve it.

As an example, we can look at [https://github.com/sameeri/ionic-starter-zen](https://github.com/sameeri/ionic-starter-zen).



