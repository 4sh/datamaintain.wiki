THIS IS A WORK IN PROGRESS

# Write a driver for Datamaintain

For now, these drivers are available:
* MongoDB

If you want to add a new driver, please. Check the contribution guidelines.

Here are the different steps you will have to follow to implement a new driver:
## Create a new gradle module
Create a new gradle module, named ```driver-<DBMS name>``` with the following tree view:
```
.
├── build.gradle.kts
└── src
    ├── main
    │   └── kotlin
    │       └── datamaintain
    │           └── db
    │               └── driver
    │                   └── <DBMS-name>
    └── test
        └── kotlin
            └── datamaintain
                └── db
                    └── driver
                        └── <DBMS-name>
```

Your ```build.gradle.kts``` should contain this:

```kotlin
plugins {
    id("org.jetbrains.kotlin.jvm")
    maven // Needed for Jitpack
}

baseProject()

repositories {
    jcenter()
}

dependencies {
    compileOnly(project(":modules:core"))
    testImplementation(project(":modules:core"))
}
```
Add your module in the ```settings.gradle.kts``` in the project root directory.

## Implement the drivers interfaces

## Add a sample

## Update the documentation

