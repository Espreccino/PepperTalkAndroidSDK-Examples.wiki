### Initialize PepperTalk

```java
 PepperTalk.getInstance(context)
                .init(clientId, clientSecret, userId)
                .connect();
```

### UIPreferences

```java
 PepperTalk.getInstance(context)
                .getUIPreferences()
                .enableImages(true)
                .enableLocations(true)
                .set();
```

### Start chat

```java
 PepperTalk.getInstance(context)
                .chatWithParticipant(participantId)
                .topicId(topicId)
                .topicTitle("Let ride!")
                .start();
```

### Listen to new messages

```java
 PepperTalk.getInstance(context)
                .registerMessageListener(new PepperTalk.MessageListener() {
                    @Override
                    public void onNewMessage(String participantId, String topicId, int unreadCount) {
                            //Update unread count in UI
                    }
                });
```