### Enable InApp Notifications

In App notifications work if the application is in the foreground but on a different screen.
Create a PepperTalk.NotificationBuilder with sound uri, notification stat icon and task stack builder.

Add the parent activity(comes to foreground onBackPressed) to the task stack builder.

```java
 Uri soundUri = RingtoneManager.getDefaultUri(RingtoneManager.TYPE_NOTIFICATION);
 PepperTalk.NotificationBuilder builder = new PepperTalk.NotificationBuilder();
 builder.notificationStatIcon(R.drawable.ic_stat_notification);
 builder.soundUri(soundUri);

 //add activity to backstack
 Intent intent1 = new Intent(getApplicationContext(), MainActivity.class);
 builder.taskStackBuilder(TaskStackBuilder.create(getApplicationContext())
                .addNextIntentWithParentStack(intent1));

 PepperTalk.getInstance(this).enabledInAppNotifications(builder);
```

### GCM Notifications

GCM notifications work if the application is in the background or closed.
You can register and enable GCM for your application at [developer.google.android][0]

Add the GCM dependency to the build.gradle

```xml
    compile 'com.google.android.gms:play-services-gcm:7.3.0'
```

#### Register GCM ID with PepperTalk

```java
 // Use Google Play and Client services to get Registration ID.
 PepperTalk.getInstance(context).registerGcm(regId);
```

#### Check is notification Intent is from PepperTalk

In your GCMIntentService check if the notification intent is from peppertalk.

```java
 PepperTalk.getInstance(context).isNotificationFromPepperTalk(intent);
```

#### Handle PepperTalk GCM notification

If the notification is from peppertalk, provide the intent with PepperTalk.NotificationBuilder to handle the notification.

```java
 Uri soundUri = RingtoneManager.getDefaultUri(RingtoneManager.TYPE_NOTIFICATION);
 PepperTalk.NotificationBuilder builder = new PepperTalk.NotificationBuilder();
 builder.notificationStatIcon(R.drawable.ic_stat_notification);
 builder.soundUri(soundUri);
 
 //add activity to backstack
 Intent intent1 = new Intent(getApplicationContext(), MainActivity.class);
 builder.taskStackBuilder(TaskStackBuilder.create(getApplicationContext())
                    .addNextIntentWithParentStack(intent1));

 PepperTalk.getInstance(this).handleNotification(intent, builder);
```

[0]: http://developer.android.com/google/gcm/gs.html