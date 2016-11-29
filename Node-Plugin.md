This plugin is used to execute [NodeJS](https://nodejs.org) scripts and install [NPM](https://www.npmjs.com/) packages from NPM or [Yarn](https://yarnpkg.com/). To start using the plugin, add this into your `build.gradle` file (see [Installing](Installing.md) for details):

```gradle
plugins {
  id "com.moowork.node" version "1.0"
}
```

# Running a NodeJS Script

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
