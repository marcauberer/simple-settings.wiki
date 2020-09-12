# PlayStoreClickListener
Opens the PlayStore page of the app when the associated preference item was clicked.

## Usage example
```
TextPref {
    title = "PlayStore page"
    summary = "Tap to show our PlayStore page"
    onClick = PlayStoreClickListener(this@MainActivity)
}
```