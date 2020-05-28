Integration of Mike Penz`s [AboutLibraries lib](https://github.com/mikepenz/AboutLibraries).

## Requirements
If you want to use the `SimpleLibsPreference` you have to meet a few more requirements, which are needed to parse the dependencies, you used within your project.

Please edit the `build.gradle` file at project level:

```gradle
buildscript {
   ...
   ext.aboutLibsVersion = '<latest-version>'
   ...
}
repositories {...}
dependencies {
   ...
   classpath "com.mikepenz.aboutlibraries.plugin:aboutlibraries-plugin:$aboutLibsVersion"
   ...
}
...
```

And the `build.gradle` file at module level:

```gradle
...
apply plugin: 'com.mikepenz.aboutlibraries.plugin'

android {...}

dependencies {
   ...
   implementation 'com.chillibits:simplesettings:<latest-version>'
   implementation 'com.google.android.material:material:<latest-version>'
   implementation 'androidx.preference:preference:<latest-version>'
   implementation "com.mikepenz:aboutlibraries-core:$aboutLibsVersion"
   implementation "com.mikepenz:aboutlibraries:$aboutLibsVersion@aar"
   ...
}
```

## Customization options
The `LibsActivity` can be styled by passing the customization parameters to the `SimpleLibsPreference` object. It then forwards the customization to the `LibsActivity`.