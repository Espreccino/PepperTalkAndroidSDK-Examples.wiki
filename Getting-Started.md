Adding PepperTalk to project
----------------------------

You can find the dependency information at [search.maven.org][0]

Gradle dependency 
```xml
 compile 'com.espreccino:peppertalk:0.4.17'
```

Maven dependency
```xml
<dependency>
 <groupId>com.espreccino</groupId>
 <artifactId>peppertalk</artifactId>
 <version>0.4.17</version>
</dependency>
````

Add ContentProvider to AndroidManifest.xml (Unique authority)

<b>${applicationId}</b> will automatically load your application package name from build.gradle. For different flavours add a suffix.
```xml
<provider
   android:name="com.espreccino.peppertalk.io.TalkProvider"
   android:authorities="${applicationId}.provider"
   android:exported="false"
   android:enabled="true"
   android:label="PepperTalk"
   android:syncable="true"
   tools:replace="android:authorities"/>
```

Download the latest aar [here] [1]

Add the dependency to pom.xml [(more info using m2eclipse)] [2]
Detailed instructions on setting up Eclipse with ADT is [here](eclipse_setup.md)

#### Permissions

The permissions used in PepperTalk.

```xml
    
    <!-- Network permissions -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    
    <!-- GCM permissions -->
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />

    <!-- Location sharing -->
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="com.google.android.providers.gsf.permission.READ_GSERVICES"/>
   
    <!-- Image sharing camera and storage -->
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-feature android:name="android.hardware.camera" />

```

[0]: http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.espreccino%22%20AND%20a%3A%22peppertalk%22
[1]: https://search.maven.org/#browse%7C-793624875 "PepperTalk SNAPSHOT"
[2]: http://books.sonatype.com/m2eclipse-book/reference/dependencies.html "m2eclipse"
