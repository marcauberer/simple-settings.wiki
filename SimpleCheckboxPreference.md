Equivalent of the `CheckboxPreference` xml tag.

## Usage
In your code:

```kotlin
SimpleSettings(this).show {
	CheckboxPref {
		title = "Title"
		summary = "Summary"
		defaultValue = true
		...
	}
}
```

In a seperate xml file:
```xml
<PreferenceScreen
    xmlns:app="http://schemas.android.com/apk/res-auto">
	
	<CheckboxPreference
    	app:key="key"
    	app:title="Title"
    	app:summary="Summary"
		app:defaultValue="true"
		... />

</PreferenceScreen>
```