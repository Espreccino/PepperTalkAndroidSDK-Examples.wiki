### Start chat

To start a conversation with a participant (user or group).
topicId and topicTitle for the conversation.

participantId can be userId or GroupId(should start with "grp:")

```java
 PepperTalk.getInstance(context)
                .chatWithParticipant(participantId)
                .topicId(topicId)
                .topicTitle("Let ride!")
                .start();
```


More information on [Creating][_create_group] Groups.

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

[_create_group]: https://github.com/Espreccino/PepperTalkAndroidSDK-Examples/wiki/Groups#groups