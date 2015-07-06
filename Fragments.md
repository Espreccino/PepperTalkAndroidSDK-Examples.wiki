#### Chat Fragment

Adding chat fragment in only java
```java

  ChatPepperFragment chatPepperFragment = ChatPepperFragment.getInstance(this, to, topicId, topicTitle);
  getSupportFragmentManager().beginTransaction()
                .add(R.id.fragment_chat, chatPepperFragment)
                .commit();
```

Adding chat fragment using xml and java
```xml
 <fragment
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:id="@+id/fragment_chat"
    android:name="com.espreccino.peppertalk.ui.ChatPepperFragment" />
```

```java

//find fragment by id in xml and set chat with participant
  ChatPepperFragment chatPepperFragment = (ChatPepperFragment) getSupportFragmentManager()
							.findFragmentById(R.id.fragment_chat);
  chatPepperFragment.chatWith(this, to, topicId, topicTitle);
```

Chat Fragment Listener
```java
  //Listen to Participant updates
  chatPepperFragment.setChatFragmentListener(new ChatPepperFragment.ChatFragmentListener() {
        @Override
        void onParticipantInfo(Participant participant) {
            super.onParticipantInfo(participant);
            updateParticipant(participant);
        }
    });
```
#### Conversations Fragment

Adding fragment using java only

```java

  ConversationsPepperFragment conversationFragment = ConversationsPepperFragment.getInstance();
  getSupportFragmentManager().beginTransaction()
                .add(R.id.fragment_conversations, conversationFragment)
                .commit();
```

Adding fragment using xml and java

```xml
  <fragment
    android:id="@+id/fragment_conversations"
    android:name="com.espreccino.peppertalk.ui.ConversationsPepperFragment"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

```java
  //find fragment by id from xml and load conversations.
  ConversationFragment conversationFragment = (ConversationsPepperFragment)
                    getSupportFragmentManager().findFragmentById(R.id.fragment_conversations);
  //show all conversations
  conversationFragment.showAllConversations();
```