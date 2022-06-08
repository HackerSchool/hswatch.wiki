# Application Android
In this section we learn how to implement the connection's base of the HSWatch through a module and create our own protocol calls from and to the watch.
This page is more focus on creating a simple application, where the focus is only in the connection itself, letting the ones that are reading this develop its own UI's as their hearts desired.

## Getting started
To getting started, as all application should, is to create a new project!
For that, one should go to `File > New > New Project` or, if it's a brand new project, there should be a button with `New Project` written.
As for specifications, it'll be only necessary an `Empty Activity`, language as `Kotlin` and API Level as `27` (Android 8.1 (Oreo)). 
For the name of the project, it can be any name, but, in terms of simplicity, the project here presented is called *HSWatch Minified*. 
The rest of the options can be the default ones.

### Getting the module
For the connection module, it will be needed to download it from this [template](template) or, if you already know from git, just add [this repository](this repository), and add to the root of the project.
After that, open the project in the Android Studio and open, in left side bar `Project`, the `Gradle Scripts > settings.gradle (Project Settings)`.
At the end of the file, add the next line:
```gradle
include ':hswatch_connection_module'
```
> This line just tells to include this submodule locally in the project building process


As final step, in a way to use this module, it's needed to add the following line under dependencies in the `Gradle Scripts > build.gradle (:app)`:
```gradle
implementation project(":hswatch_connection_module")
```

After all this, we can use now the module `hswatch_connection` in the project without a problem.
To prove it, one could install the application directly to a physical device, which will be the next topic to cover.

### Setup the application
First
