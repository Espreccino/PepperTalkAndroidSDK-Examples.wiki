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

#### Color everything PepperTalk

Download [settings_peppertalk.xml][_settings] and save it in your [/res/values][_res_values] folder of your project.

Edit the colors and chat bubbles.

[_settings]: https://raw.githubusercontent.com/Espreccino/PepperTalkAndroidSDK-Examples/master/settings_peppertalk.xml
[_res_values]: https://github.com/Espreccino/PepperTalkAndroidSDK-Examples/tree/master/app/src/main/res/values