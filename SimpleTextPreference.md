Equivalent of the `Preference` xml tag.

## Usage
In your code:

```kotlin
SimpleSettings(this).show {
	TextPref {
		title = "Title"
		summary = "Summary"
		...
	}
}
```

In a seperate xml file:
```xml
<PreferenceScreen
    xmlns:app="http://schemas.android.com/apk/res-auto">
	
	<Preference
    	app:key="key"
    	app:title="Title"
    	app:summary="Summary"
		... />

</PreferenceScreen>
```

## Customization options
