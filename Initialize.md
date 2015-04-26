### Initialize PepperTalk

Initialize peppertalk with unique clientId, clientSecret and userId.

User ID will be the primary entry point to peppertalk and will be used as id to send messages.

```java
 PepperTalk.getInstance(context)
                .init(clientId, clientSecret, userId)
                .connect();
```

### UIPreferences

Setup your UI preferences for PepperTalk. Enable/Disable locations or images.

```java
 PepperTalk.getInstance(context)
                .getUIPreferences()
                .enableImages(true)
                .enableLocations(true)
                .set();
```