![output](https://github.com/Avocarrot/koukouroukou/blob/master/example_assets/test00.png)

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:background="#f0000f">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Hello Avocarrot"
        android:textSize="16sp"
        android:gravity="center"
        android:textColor="#dedede"
        android:padding="20dp"/>

    <View
        android:layout_width="80dp"
        android:layout_height="80dp"
        android:layout_margin="10dp"
        android:layout_gravity="center"
        android:background="#00f000"/>

</LinearLayout>
```

```javascript
{
	"views": [{
		"views": [],
		"properties": [{
			"value": "match_parent",
			"type": "dimen",
			"name": "layout_width"
		},
		{
			"value": "wrap_content",
			"type": "dimen",
			"name": "layout_height"
		},
		{
			"value": "Hello Avocarrot",
			"type": "string",
			"name": "text"
		},
		{
			"value": "16sp",
			"type": "dimen",
			"name": "textSize"
		},
		{
			"value": "center",
			"type": "string",
			"name": "gravity"
		},
		{
			"value": "#dedede",
			"type": "color",
			"name": "textColor"
		},
		{
			"value": "20dp",
			"type": "dimen",
			"name": "padding"
		}],
		"widget": "TextView"
	},
	{
		"views": [],
		"properties": [{
			"value": "80dp",
			"type": "dimen",
			"name": "layout_width"
		},
		{
			"value": "80dp",
			"type": "dimen",
			"name": "layout_height"
		},
		{
			"value": "10dp",
			"type": "dimen",
			"name": "layout_margin"
		},
		{
			"value": "center",
			"type": "string",
			"name": "layout_gravity"
		},
		{
			"value": "#00f000",
			"type": "color",
			"name": "background"
		}],
		"widget": "android.view.View"
	}],
	"properties": [{
		"value": "match_parent",
		"type": "dimen",
		"name": "layout_width"
	},
	{
		"value": "match_parent",
		"type": "dimen",
		"name": "layout_height"
	},
	{
		"value": "vertical",
		"type": "string",
		"name": "orientation"
	},
	{
		"value": "#f0000f",
		"type": "color",
		"name": "background"
	}],
	"widget": "LinearLayout"
}
```