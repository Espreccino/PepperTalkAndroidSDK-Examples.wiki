## Groups

### Create Group

Create a new group. grpId should start with "grp:"
```java
  PepperTalk.getInstance(this)
                .createGroup(grpId, grpName, grpImgUrl, grpMembersList, new GroupCallback() {
                    @Override
                    public void onSuccess(final com.espreccino.peppertalk.Group group) {
                                        
                    }

                    @Override
                    public void onFail(PepperTalkError error) {
                        error.printStackTrace();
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
                                        
                    }

                    @Override
                    public void onFail(PepperTalkError error) {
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
                                        
                    }

                    @Override
                    public void onFail(PepperTalkError error) {
                        error.printStackTrace();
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
                                        
                    }

                    @Override
                    public void onFail(PepperTalkError error) {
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
                                        
                    }

                    @Override
                    public void onFail(PepperTalkError error) {
                    }
                });
```