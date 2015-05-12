## Groups

### Get Group Information

Get group information with group id.
Note: Group Id should start with grp:

```java

  PepperTalk.getInstance(context)
                .getGroup(groupId, new GroupCallback() {
                    @Override
                    public void onSuccess(Group group) {
                       //Group info         
                    }	
                    @Override
                    public void onFail(PepperTalkError error) {

                    }
                 });
```

### Create Group

Create a new group. groupId should start with "grp:"
```java
  PepperTalk.getInstance(this)
                .createGroup(groupId, groupName, groupImgUrl, groupMembersList, new GroupCallback() {
                    @Override
                    public void onSuccess(Group group) {
                           //group created
                    }

                    @Override
                    public void onFail(PepperTalkError error) {
                           //failed to create group
                    }
                });
```

### Join Group

Join members to an existing group.

```java
  PepperTalk.getInstance(this)
                .joinGroup(groupId, groupMembersList, new GroupCallback() {
                    @Override
                    public void onSuccess(Group group) {
                           //joined group
                    }

                    @Override
                    public void onFail(PepperTalkError error) {
                           //failed to join group
                    }
                });
```

### Update Group

Update an existing group name and image.

```java
  PepperTalk.getInstance(this)
                .updateGroup(groupId, groupName, groupImgUrl, new GroupCallback() {
                    @Override
                    public void onSuccess(Group group) {
                           //group updated
                    }

                    @Override
                    public void onFail(PepperTalkError error) {
                           //failed to update group
                    }
                });
```

### Leave Group

Leave a group.

```java
  PepperTalk.getInstance(this)
                .leaveGroup(groupId, groupMembersList, new GroupCallback() {
                    @Override
                    public void onSuccess(Group group) {
                           //successfully left group   
                    }

                    @Override
                    public void onFail(PepperTalkError error) {
                           //failed leaving group
                    }
                });
```

### Delete Group

Delete existing group.

```java
  PepperTalk.getInstance(this)
                .deleteGroup(groupId, new GroupCallback() {
                    @Override
                    public void onSuccess(Group group) {
                           //successfully deleted group
                    }

                    @Override
                    public void onFail(PepperTalkError error) {
                           //failed deleting group
                    }
                });
```