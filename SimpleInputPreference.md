Equivalent of the `EditTextPreference` xml tag.

## Usage
In your code:

```kotlin
SimpleSettings(this).show {
	InputPref {
		title = "Title"
		summary = "Summary"
		defaultValue = "Default text"
		...
	}
}
```

In a seperate xml file:
```xml
<PreferenceScreen
    xmlns:app="http://schemas.android.com/apk/res-auto">
	
	<EditTextPreference
    	app:key="key"
    	app:title="Title"
    	app:summary="Summary"
		defaultValue = "Default text"
		... />

</PreferenceScreen>
```