The library's Android code has been [OO-designed](https://en.wikipedia.org/wiki/Object-oriented_design), making it flexible and customizable.

## Customizing Notifications Layout

The [Android notifications SDK](https://developer.android.com/guide/topics/ui/notifiers/notifications.html) is feature-rich and allows far more than the plain title/message layout provided by the framework as a default:

![](default_notif.jpg)

Here are a few example (taken from Google's developers guide):

<img height=480 src="https://developer.android.com/images/ui/notifications/notification_drawer.png"/>

Any of these examples (extended layouts, custom icons, buttons and more) can be easily applied by framework users. We'll use the first notification (titled _The Big Meeting_) as a reference to explain how -- assuming the content (title and message) were provided by the incoming notification data.

### Step 1: Custom Push-Notification Class

All of the notification handling business logic is done by the `PushNotification` class. The first step is to inherit your version of it:

```java
public class MyPushNotification extends PushNotification {

    public MyPushNotification(Context context, Bundle bundle, AppLifecycleFacade appLifecycleFacade) {
        super(context, bundle, appLifecycleFacade);
    }

    @Override
    protected Notification.Builder getNotificationBuilder(PendingIntent intent) {
        final Resources resources = mContext.getResources();

        // First, get a builder initialized with defaults from the core class.
        final Notification.Builder builder = super.getNotificationBuilder(intent);

        // Set our custom overrides --

        // Enable 'extended' layout (extends on down-stroke gesture):
        final Notification.BigTextStyle extendedNotificationStyle =
                new Notification.BigTextStyle()
                    .bigText(mNotificationProps.getBody()); // "The Big Meeting"
        builder.setStyle(extendedNotificationStyle);

        // Set custom-action icon.
        builder.setSmallIcon(R.drawable.meeting_icon)
                .setColor(resources.getColor(R.color.notification_bkg_color)); // Blue-ish

        // Add 'map' action.
        Notification.Action openMapAction = new Notification.Action(
                R.drawable.action_map,
                resources.getString(R.string.action_map),
                MyIntentUtils.getMapIntent(mNotificationProps.asBundle().getString('location')));
        builder.addAction(openMapAction);

        // Add 'email guests' action.
        Notification.Action emailGuestsAction = new Notification.Action(
                R.drawable.action_email_guests,
                resources.getString(R.string.action_email_guests),
                MyIntentUtils.getComposeEmailIntent(mNotificationProps.asBundle().getStringArrayList('invited')));
        builder.addAction(emailGuestsAction);

        return builder;
    }
}
```

## Step 2: Push Notifications Class Registration

```java
public class MainApplication
	extends Application
	implements ReactApplication,
              INotificationsApplication // Label-interface telling the framework you have a custom notification class
{
	// ...
	
    /**
     * Implementation of INotificationsApplication:
     * Overridden to return our custom {@linkplain MyPushNotification} class instead of
     * the default {@linkplain com.wix.reactnativenotifications.core.notification.PushNotification}.
     */
    @Override
    public IPushNotification getPushNotification(Context context, Bundle bundle, AppLifecycleFacade defaultFacade) {
        return new MyPushNotification(context, bundle, defaultFacade);
    }
}
```

### Pro Tip: Create Your Own Version of PushNotificationProps

