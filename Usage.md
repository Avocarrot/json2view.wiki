# Usage

#### example 00 
create and attach view in the activity
```java
JSONObject jsonObject = ... // load from network, sdcard etc
View sampleView = DynamicView.createView(this, jsonObject);
sampleView.setLayoutParams(
   new WindowManager.LayoutParams(
      WindowManager.LayoutParams.MATCH_PARENT,
      WindowManager.LayoutParams.MATCH_PARENT));
setContentView(sampleView);
```

#### example 01 
create and attach view in the specific Parent (created from xml)
```java
/* load xml layout */
setContentView(R.layout.main);
ViewParent viewParent = (ViewParent) findViewById(R.id.parent_view_id)
JSONObject jsonObject = ... // load from network, sdcard etc
View sampleView = DynamicView.createView(this, jsonObject, viewParent);
```

#### example 02 
create a view and get reference to specific children in the view tree
```java
static public class SampleViewHolder {
   /* we need the View with id testClick */
   @DynamicViewId(id = "testClick")
   public View clickableView;

   /* Constructor must be public */
   public SampleViewHolder() {}
}

...

@Override
protected void onCreate(Bundle savedInstanceState) {
   /* load xml layout */
   setContentView(R.layout.main);
   ViewParent viewParent = (ViewParent) findViewById(R.id.parent_view_id)
   JSONObject jsonObject = ... // load from network, sdcard etc
   /* attach the view from the json in parent and add a tag in sampleView.
      The tag's class is SampleViewHolder and the object that Annotated @DynamicViewId 
      will be the reference to the actual view created that has the id (that is argument in the annotation)
      In this example the json contains a view with id "testClick" and the View return in clickableView
   */
   View sampleView = 
      DynamicView.createView(this, jsonObject, viewParent, SampleViewHolder.class);
   ((SampleViewHolder) sampleView.getTag())
      .clickableView.setOnClickListener( /* attach to click listener */ );

}
```