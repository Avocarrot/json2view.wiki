![output](https://github.com/Avocarrot/koukouroukou/blob/master/example_assets/test01.png)

```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:background="#f0000f">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_below="@+id/top_left"
        android:layout_toRightOf="@+id/top_left"
        android:layout_above="@+id/bottom_right"
        android:layout_toLeftOf="@+id/bottom_right"
        android:text="Hello Avocarrot"
        android:textSize="20sp"
        android:gravity="center"
        android:textColor="#dedede"
        android:background="#99D0D0D0" />

    <View
        android:id="@+id/top_left"
        android:layout_width="50dp"
        android:layout_height="50dp"
        android:layout_alignParentLeft="true"
        android:layout_alignParentTop="true"
        android:background="#000000"/>
    <View
        android:id="@+id/top_right"
        android:layout_width="50dp"
        android:layout_height="50dp"
        android:layout_alignParentRight="true"
        android:layout_alignParentTop="true"
        android:background="#000000"/>
    <View
        android:id="@+id/bottom_left"
        android:layout_width="50dp"
        android:layout_height="50dp"
        android:layout_alignParentLeft="true"
        android:layout_alignParentBottom="true"
        android:background="#000000"/>
    <View
        android:id="@+id/bottom_right"
        android:layout_width="50dp"
        android:layout_height="50dp"
        android:layout_alignParentRight="true"
        android:layout_alignParentBottom="true"
        android:background="#000000"/>

</RelativeLayout>
```

```javascript
{
	"views": [{
		"views": [],
		"properties": [{
			"value": "wrap_content",
			"type": "dimen",
			"name": "layout_width"
		},
		{
			"value": "wrap_content",
			"type": "dimen",
			"name": "layout_height"
		},
		{
			"value": "top_left",
			"type": "ref",
			"name": "layout_below"
		},
		{
			"value": "top_left",
			"type": "ref",
			"name": "layout_toRightOf"
		},
		{
			"value": "bottom_right",
			"type": "ref",
			"name": "layout_above"
		},
		{
			"value": "bottom_right",
			"type": "ref",
			"name": "layout_toLeftOf"
		},
		{
			"value": "Hello Avocarrot",
			"type": "string",
			"name": "text"
		},
		{
			"value": "20sp",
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
			"value": "#99D0D0D0",
			"type": "color",
			"name": "background"
		}],
		"widget": "TextView"
	},
	{
		"views": [],
		"properties": [{
			"value": "top_left",
			"type": "ref",
			"name": "id"
		},
		{
			"value": "50dp",
			"type": "dimen",
			"name": "layout_width"
		},
		{
			"value": "50dp",
			"type": "dimen",
			"name": "layout_height"
		},
		{
			"value": "true",
			"type": "BOOLEAN",
			"name": "layout_alignParentLeft"
		},
		{
			"value": "true",
			"type": "BOOLEAN",
			"name": "layout_alignParentTop"
		},
		{
			"value": "#000000",
			"type": "color",
			"name": "background"
		}],
		"widget": "android.view.View"
	},
	{
		"views": [],
		"properties": [{
			"value": "top_right",
			"type": "ref",
			"name": "id"
		},
		{
			"value": "50dp",
			"type": "dimen",
			"name": "layout_width"
		},
		{
			"value": "50dp",
			"type": "dimen",
			"name": "layout_height"
		},
		{
			"value": "true",
			"type": "BOOLEAN",
			"name": "layout_alignParentRight"
		},
		{
			"value": "true",
			"type": "BOOLEAN",
			"name": "layout_alignParentTop"
		},
		{
			"value": "#000000",
			"type": "color",
			"name": "background"
		}],
		"widget": "android.view.View"
	},
	{
		"views": [],
		"properties": [{
			"value": "bottom_left",
			"type": "ref",
			"name": "id"
		},
		{
			"value": "50dp",
			"type": "dimen",
			"name": "layout_width"
		},
		{
			"value": "50dp",
			"type": "dimen",
			"name": "layout_height"
		},
		{
			"value": "true",
			"type": "BOOLEAN",
			"name": "layout_alignParentLeft"
		},
		{
			"value": "true",
			"type": "BOOLEAN",
			"name": "layout_alignParentBottom"
		},
		{
			"value": "#000000",
			"type": "color",
			"name": "background"
		}],
		"widget": "android.view.View"
	},
	{
		"views": [],
		"properties": [{
			"value": "bottom_right",
			"type": "ref",
			"name": "id"
		},
		{
			"value": "50dp",
			"type": "dimen",
			"name": "layout_width"
		},
		{
			"value": "50dp",
			"type": "dimen",
			"name": "layout_height"
		},
		{
			"value": "true",
			"type": "BOOLEAN",
			"name": "layout_alignParentRight"
		},
		{
			"value": "true",
			"type": "BOOLEAN",
			"name": "layout_alignParentBottom"
		},
		{
			"value": "#000000",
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
	"widget": "RelativeLayout"
}
```
