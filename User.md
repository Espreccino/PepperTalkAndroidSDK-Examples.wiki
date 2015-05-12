#### Get User Information

```java
  PepperTalk.getInstance(context)
                 .getUser(userId, new UserCallback() {
                      @Override
                      public void onSuccess(User user) {
                          //user info
                      }
                      @Override
                      public void onFail(PepperTalkError error) {

                      }});
```