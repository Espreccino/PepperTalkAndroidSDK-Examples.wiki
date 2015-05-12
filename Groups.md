## Groups

### Get Group Information

Get group information with group id.
Note: Group Id should start with grp:

```java

  PepperTalk.getInstance(context)
                 .getGroup(groupID, new GroupCallback() {
                  @Override
                  public void onSuccess(Group group) {
                    //Group info         
                  }	
                  @Override
                  public void onFail(PepperTalkError error) {

                  }});
```

### Create Group

Create a new group. grpId should start with "grp:"
```java
  PepperTalk.getInstance(this)
                .createGroup(grpId, grpName, grpImgUrl, grpMembersList, new GroupCallback() {
                    @Override
                    public void onSuccess(final com.espreccino.peppertalk.Group group) {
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
                .joinGroup(grpId, grpMembersList, new GroupCallback() {
                    @Override
                    public void onSuccess(final com.espreccino.peppertalk.Group group) {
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
                .updateGroup(grpId, grpName, grpImgUrl, new GroupCallback() {
                    @Override
                    public void onSuccess(final com.espreccino.peppertalk.Group group) {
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
                .leaveGroup(grpId, grpMembersList, new GroupCallback() {
                    @Override
                    public void onSuccess(final com.espreccino.peppertalk.Group group) {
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
                .deleteGroup(grpId, new GroupCallback() {
                    @Override
                    public void onSuccess(final com.espreccino.peppertalk.Group group) {
                           //successfully deleted group
                    }

                    @Override
                    public void onFail(PepperTalkError error) {
                           //failed deleting group
                    }
                });
```