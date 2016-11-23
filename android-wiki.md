# Android Customizations

The library's Android code has been [OO-designed](https://en.wikipedia.org/wiki/Object-oriented_design), making it flexible and customizable.

## Customizing Notifications Layout on Android

The [Android notifications SDK](https://developer.android.com/guide/topics/ui/notifiers/notifications.html) is feature-rich and allows far more than the plain title/message layout provided by the framework as a default:

![](default_notif.jpg)

Here are a few example (taken from Google's developers guide):

<img height=480 src="https://developer.android.com/images/ui/notifications/notification_drawer.png"/>

Any of these examples (extended layouts, custom icons, buttons and more) can be easily applied by framework users. We'll use the first notification ('The Big Meeting') as a reference to explain how.

### Step 1: Custom Push-Notification Class


