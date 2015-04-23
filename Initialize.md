Initialize PepperTalk

```java
 PepperTalk.getInstance(context)
                .init(clientId, clientSecret, userId)
                .connect();
```

UIPreferences

```java
 PepperTalk.getInstance(context)
                .getUIPreferences()
                .enableImages(true)
                .enableLocations(true)
                .set();
```

Enable InApp Notifications

```java
 Intent intent1 = new Intent(getApplicationContext(), MainActivity.class);
 Uri soundUri = RingtoneManager.getDefaultUri(RingtoneManager.TYPE_NOTIFICATION);
 PepperTalk.NotificationBuilder builder = new PepperTalk.NotificationBuilder();
 builder.notificationStatIcon(R.mipmap.ic_launcher);
 builder.soundUri(soundUri);
 builder.taskStackBuilder(TaskStackBuilder.create(getApplicationContext())
                .addNextIntentWithParentStack(intent1));

 PepperTalk.getInstance(this).enabledInAppNotifications(builder);
```

Start a Conversation with user or group

```java
 PepperTalk.getInstance(context)
                .chatWithParticipant(participantId)
                .topicId(topicId)
                .topicTitle("Let ride!")
                .start();
```

Message Listener 
- New Message
- Unread count

```java
 PepperTalk.getInstance(context)
                .registerMessageListener(new PepperTalk.MessageListener() {
                    @Override
                    public void onNewMessage(String participantId, String topicId, int unreadCount) {
                            //Update unread count in UI
                    }
                });
```