Equivalent of the `MultiSelectListPreference` xml tag.

## Usage
In your code:

```kotlin
SimpleSettings(this).show {
	MSListPref {
		title = "Title"
		simpleSummaryProvider = true
        entries = listOf("Apple", "Banana", "Avocado", "Pineapple")
		...
	}
}
```

In a seperate xml file:
```xml
<PreferenceScreen
    xmlns:app="http://schemas.android.com/apk/res-auto">
	
	<MultiSelectListPreference
    	app:key="key"
    	app:title="Title"
    	app:summary="Summary"
		app:entries="@array/fruits"
        app:entryValues="@array/fruits_values"
        app:defaultValue="@array/fruits_default_values"
		... />

</PreferenceScreen>
```