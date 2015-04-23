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

GCM Notifications

### Register GCM ID with PepperTalk

```java
// Use Google Play and Client services to get Registration ID.

PepperTalk.getInstance(context).registerGcm(regId);

```

### Check is notification Intent is from PepperTalk [Code] [6]

```java
    PepperTalk.getInstance(context).isNotificationFromPepperTalk(intent);
```

### Handle PepperTalk GCM notification [Code] [7]

```java

      Uri soundUri = RingtoneManager.getDefaultUri(RingtoneManager.TYPE_NOTIFICATION);
      PepperTalk.NotificationBuilder builder = new PepperTalk.NotificationBuilder();
      builder.notificationStatIcon(R.drawable.ic_stat_notification);
      builder.soundUri(soundUri);
      Intent intent1 = new Intent(getApplicationContext(), MainActivity.class);
      builder.taskStackBuilder(TaskStackBuilder.create(getApplicationContext())
                    .addNextIntentWithParentStack(intent1));

      PepperTalk.getInstance(this).handleNotification(intent, builder);
```

