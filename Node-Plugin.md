This plugin enables you to run any NodeJS script as part of your build. It does not depend on NodeJS (or NPM) being installed on your system. The plugin will download and manage NodeJS distributions, unpack them into your local `.gradle` directory and use them from there.

## Installing the Plugin

Releases of this plugin are hosted at [Bintray](http://bintray.com) and is part of the [jCenter
repository](https://bintray.com/bintray/jcenter). Development builds are published for every commit to the master branch. These `SNAPSHOT`s are hosted on the [OJO repository](http://oss.jfrog.org) and to use them
you will need to add OJO to your `buildscript` configuration.

Setup the plugin like this:

```
plugins {
  id "com.moowork.node" version "1.0"
}
```

Or:
```
buildscript {
  repositories {
    jcenter()
  }
 
  dependencies {
    classpath "com.moowork.gradle:gradle-node-plugin:1.0"
  }
}

apply plugin: 'com.moowork.node'
```
