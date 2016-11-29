This plugin is used to execute [NodeJS](https://nodejs.org) scripts and install [NPM](https://www.npmjs.com/) packages from NPM or [Yarn](https://yarnpkg.com/). To start using the plugin, add this into your `build.gradle` file (see [Installing](Installing.md) for details):

```gradle
plugins {
  id "com.moowork.node" version "1.0"
}
```

## Running a NodeJS Script

To use this plugin you have to define some tasks in your `build.gradle` file. If you have a NodeJS script in `src/scripts/my.js`, then you can execute this by defining the following Gradle task:

```gradle
task myScript(type: NodeTask) {
  script = file('src/scripts/my.js')
}
```

You can also add arguments, like this:

```gradle
task myScript(type: NodeTask) {
  script = file('src/scripts/my.js')
  args = ['arg1', 'arg2']
}
```

`NodeTask` is a wrapper around the core `Exec` task. You can set the `ignoreExitValue` property on it:

```gradle
task myScript(type: NodeTask) {
  script = file('src/scripts/my.js')
  ignoreExitValue = true
}
````

You can also customize all other values on the `ExecSpec` by passing a closure to `execOverrides`. It's executed last, possibly overriding already set parameters.

```gradle
task myScript(type: NodeTask) {
  script = file('src/scripts/my.js')
  execOverrides {
    it.ignoreExitValue = true
    it.workingDir = 'somewhere'
    it.standardOutput = new FileOutputStream('logs/my.log')
  }
}
```

When executing this for the first time, it will run a nodeSetup task that downloads NodeJS (for your platform) and NPM (Node Package Manager) if on windows (other platforms include it into the distribution).


## Executing `npm` Tasks

When adding the node plugin, you will have a `npmInstall` task already added. This task will execute `npm install` and installs all dependencies in `package.json`. It will only run when changes are made to `package.json` or `node_modules`. Execute it like this:

```bash
$ gradle npmInstall
```

All npm command can also be invoked using underscore notation based on a gradle rule:

```bash
$ gradle npm_install
$ gradle npm_update
$ gradle npm_list
$ gradle npm_cache_clean
...
```

These however are not shown when running gradle tasks, as they generated dynamically. However they can be used for dependency declarations, such as:

```gradle
npm_install.dependsOn(npm_cache_clean)
```

More arguments can be passed via the `build.gradle` file:

```gradle
npm_update {
  args = ['--production', '--loglevel', 'warn']
}
```

If you want to extend the tasks more or create custom variants, you can extend the class `NpmTask`:

```gradle
task installExpress(type: NpmTask) {
  // install the express package only
  args = ['install', 'express', '--save-dev']
}
```


## Executing Yarn Tasks

When adding the node plugin, you will have a yarn task already added. This task will execute `yarn` and installs all dependencies in `package.json`. It will only run when changes are made to `package.json`, `yarn.lock`, or `node_modules`. Execute it like this:

```bash
$ gradle yarn
```

All npm command can also be invoked using underscore notation based on a gradle rule:

```bash
$ gradle yarn_install
$ gradle yarn_upgrade
$ gradle yarn_ls
$ gradle yarn_cache_clean
...
```

These however are not shown when running gradle tasks, as they generated dynamically. However they can be used for dependency declarations, such as:

```gradle
yarn_install.dependsOn(yarn_cache_clean)
```

More arguments can be passed via the `build.gradle` file:

```gradle
yarn_cache_clean {
  args = ['--no-emoji', '--json']
}
```

If you want to extend the tasks more or create custom variants, you can extend the class `YarnTask`:

```gradle
task addExpress(type: YarnTask) {
  // add the express package only
  args = ['add', 'express', '--dev']
}
```
