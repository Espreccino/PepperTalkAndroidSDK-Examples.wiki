#### Set a theme for chat and conversations

In /values/styles.xml create a theme with parent Theme.PepperTalk
```xml
  <style name="Theme.Custom" parent="@style/Theme.PepperTalk">

    <item name="colorPrimaryDark">@color/primary_dark</item>
    <item name="colorPrimary">@color/primary</item>
    <item name="colorAccent">@color/accent</item>

    <item name="android:colorPrimaryDark" tools:ignore="NewApi">@color/primary_dark</item>
    <item name="android:colorPrimary" tools:ignore="NewApi">@color/primary</item>
    <item name="android:colorAccent" tools:ignore="NewApi">@color/accent</item>
  </style>
```

Set the theme to your UIPreferences

```java

  PepperTalk.getInstance(this)
                 .getUIPreferences()
                 .enableImages(true)
                 .enableLocations(true)
                 .theme(R.style.Theme_Custom)
                 .set();
```