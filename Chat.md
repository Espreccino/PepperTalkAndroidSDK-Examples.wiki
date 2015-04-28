### Start chat

To start a conversation with a [Participant][_participant] (user or group) in [Topic][_topic] (topicId and topicTitle) for the conversation.

participantId can be a userId or GroupId(should start with "grp:")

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

[_participant]: http://developers.getpeppertalk.com/#participant
[_topic]: http://developers.getpeppertalk.com/#topics
[_create_group]: https://github.com/Espreccino/PepperTalkAndroidSDK-Examples/wiki/Groups#groups