### Initialize PepperTalk

Initialize peppertalk with unique clientId, clientSecret and userId.

User ID will be the primary entry point to peppertalk and will be used as id to send messages.

```java
 PepperTalk.getInstance(context)
                .init(clientId, clientSecret, userId)
                .connect();
```

Initialize peppertalk using a SSOtoken

```java

  PepperTalk.getInstance(this)
                    .init(clientId, "userId, new PepperTalk.SSOTokenGenerator() {
                        @Override
                        public void getSSOToken(final PepperTalk.SSOTokenGenerator.Callback callback) {
                            callback.onSuccess(ssoToken);
                        }
                    }).connect();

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

### Update User

Update the user initialized with Peppertalk

```java
  PepperTalk.getInstance(context)
                .updateUser(userName, imageUrl, new UserCallback() {
                    @Override
                    public void onSuccess(com.espreccino.peppertalk.User user) {
                        //updated user
                    }

                    @Override
                    public void onFail(PepperTalkError error) {
                        //failed to update user
                    }
                });
```

### Logout

Logout and remove device from PepperTalk.

```java
   PepperTalk.getInstance(context).logout(new TalkCallback<Void>() {
                  @Override
                    public void onSuccess(Void object) {

                    }

                    @Override
                    public void onFail(PepperTalkError error) {

                    }
                });
```

### PepperTalk Initialized

Check if PepperTalk is initialized. Throws Exception.
```java
   PepperTalk.getInstance(context).isInitialized()
```

### PepperTalk Connected

Check if PepperTalk is connected to the server.
Useful when you want to send custom data.

If PepperTalk is initialized we automatically manage connections.

```java
   PepperTalk.getInstance(context).isConnected()
```