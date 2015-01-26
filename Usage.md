# Usage

### example 00 
create and attach view in the activity

```java
View sampleView = DynamicView.createView(this, jsonObject);
sampleView.setLayoutParams(new WindowManager.LayoutParams(WindowManager.LayoutParams.MATCH_PARENT, WindowManager.LayoutParams.MATCH_PARENT));
setContentView(sampleView);
```
