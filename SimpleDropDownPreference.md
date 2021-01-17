Equivalent of the `DropDownPreference` xml tag.

## Usage
In your code:

```kotlin
SimpleSettings(this).show {
	TextPref {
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
	
	<DropDownPreference
    	app:key="key"
    	app:title="Title"
    	app:entries="@array/fruits"
        app:entryValues="@array/fruits_values"
        app:defaultValue="3"
        app:useSimpleSummaryProvider="true"
		... />

</PreferenceScreen>
```