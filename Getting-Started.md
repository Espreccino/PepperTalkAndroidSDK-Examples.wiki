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

[0]: http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.espreccino%22%20AND%20a%3A%22peppertalk%22