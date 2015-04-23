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

### Start chat

To start a conversation with a participant (user or group). 
TopicId and TopicTitle for the conversation.

```java
 PepperTalk.getInstance(context)
                .chatWithParticipant(participantId)
                .topicId(topicId)
                .topicTitle("Let ride!")
                .start();
```

### Listen to new messages

Listen to new incoming messages from other users. Useful to update count or user information on your UI.

```java
 PepperTalk.getInstance(context)
                .registerMessageListener(new PepperTalk.MessageListener() {
                    @Override
                    public void onNewMessage(String participantId, String topicId, int unreadCount) {
                            //Update unread count in UI
                    }
                });
```