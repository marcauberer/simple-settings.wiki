# WebsiteClickListener
Opens a website in the default browser application.

## Usage example
```
TextPref {
    title = "Website"
    summary = "Tap to open my homepage"
    onClick = WebsiteClickListener(this@MainActivity, "https://www.marc-auberer.de")
}
```