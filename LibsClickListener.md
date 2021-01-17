As alternative for the [SimpleLibsPreference](SimpleLibsPreference), as ClickListener on another preference type or for the use with the XML configuration there is the LibsClickListener. It acts the same like the [SimpleLibsPreference](SimpleLibsPreference). Please note, that you need to meet the same requirements, like you need with the [SimpleLibsPreference](SimpleLibsPreference).

## Usage example
```kotlin
TextPref {
    title = "PlayStore page"
    summary = "Tap to show our PlayStore page"
    onClick = LibsClickListener(this@MainActivity)
}
```