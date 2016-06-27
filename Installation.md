Releases of this plugin are hosted at [Bintray](http://bintray.com) and is part of the [jCenter
repository](https://bintray.com/bintray/jcenter). Development builds are published for every commit to the master branch. These `SNAPSHOT`s are hosted on the [OJO repository](http://oss.jfrog.org) and to use them
you will need to add OJO to your `buildscript` configuration.

It's actually 3 plugins in one:

* [Node Plugin](Node Plugin) (`com.moowork.node`)
* [Grunt Plugin](Grunt Plugin) (`com.moowork.grunt`)
* [Gulp Plugin](Gulp Plugin) (`com.moowork.gulp`)

Setup the plugin like this:

```
plugins {
  id "com.moowork.node" version "1.0"
  id "com.moowork.grunt" version "1.0"
  id "com.moowork.gulp" version "1.0"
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
apply plugin: 'com.moowork.grunt'
apply plugin: 'com.moowork.gulp'
```
