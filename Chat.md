### Start chat

To start a conversation with a participant (user or group).
TopicId and TopicTitle for the conversation.

GroupID should start with "grp:"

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