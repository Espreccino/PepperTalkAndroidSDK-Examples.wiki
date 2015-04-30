##### Enable Locations

Google Play Services version [7.3.0][_play_services]

This granular dependency is already added to PepperTalk as part of Location services.
```xml
    compile 'com.google.android.gms:play-services-location:7.3.0'
```

[Getting Started][_google_services] with Google services on Android.
Enable Places and Maps for Android. More info [here][_places_api]

Add your API key to your app manifest as shown in the following code sample, 
replacing API_KEY with your own API key:

```xml
<application>
  ...
  <meta-data
      android:name="com.google.android.geo.API_KEY"
      android:value="API_KEY"/>
</application>
```
Note: You need an Android API key, not a browser key. You can use the same API key for your Google Maps Android API v2 apps and your Google Places API for Android apps.

Location option will be disabled if the key is not available.


[_play_services]: https://developer.android.com/google/play-services/index.html
[_google_services]: http://developer.android.com/google/gcm/gs.html
[_places_api]: https://developers.google.com/places/android/start