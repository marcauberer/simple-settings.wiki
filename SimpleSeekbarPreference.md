Equivalent of the `SeekbarPreference` xml tag.

## Usage
In your code:

```kotlin
SimpleSettings(this).show {
	TextPref {
		title = "Title"
		summary = "Summary"
		min = 1
        max = 30
        defaultValue = 22
        showValue = true
		...
	}
}
```

In a seperate xml file:
```xml
<PreferenceScreen
    xmlns:app="http://schemas.android.com/apk/res-auto">
	
	<SeekbarPreference
    	app:key="key"
    	app:title="Title"
    	app:summary="Summary"
		app:min="1"
        android:max="30"
        app:showSeekBarValue="true"
        app:defaultValue="22"
		... />

</PreferenceScreen>
```