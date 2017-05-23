This notifications library has been written, first and foremost, to provide a flexible & customizable cross-platform notifications solution for any React-Native project.

As such, it is optimized to work well under the assumptions that React-Native makes. In order to introduce innovative navigation solutions, however, our homebrewed [react-native-navigation (RNN)](https://github.com/wix/react-native-navigation) project breaks some of these assumptions. Hence, in order to get our notifications solution to play nice with project using RNN, a few minor adjustments have to be made.

## Replace the default AppLifecycleFacade implementation

Integrate a custom implementation of the default [AppLifecycleFacade](https://github.com/wix/react-native-notifications/blob/master/android/src/main/java/com/wix/reactnativenotifications/core/AppLifecycleFacade.java) by copy&pasting [this Gist on Github](https://gist.github.com/d4vidi/8dfa9e3c3bfe5412f5832f88845af5a6) onto a file named `NotificationsLifecycleFacade.java` in your own project (be sure to fix the associated package name in the file's first line).

Then, make it go-live, by:

1. If you haven't already done so, get your Android `NavigationApplication` class to implement the [`INotificationsApplication`](https://github.com/wix/react-native-notifications/blob/master/android/src/main/java/com/wix/reactnativenotifications/core/notification/INotificationsApplication.java) interface.
2. If you haven't already done so, create a class that inherits the library's `PushNotification` class (see below), that in the very least overrides the constructor.
3. In your implementation of `INotificationsApplication.getPushNotification()` (you're actually overridding the default `PushNotification` instantiation), be sure to pass in an object of the custom facade.
4. Attach the custom facade implementation to react-native-navigation on app-init.

Summary:

```java
// CustomPushNotification.java
public class CustomPushNotification extends PushNotification {

    public CustomPushNotification(Context context, Bundle bundle, AppLifecycleFacade appLifecycleFacade, AppLaunchHelper appLaunchHelper, JsIOHelper jsIoHelper) {
        super(context, bundle, appLifecycleFacade, appLaunchHelper, jsIoHelper);
    }
}
```

```java
// MainApplication.java
public class MainApplication extends NavigationApplication implements INotificationsApplication {

    private NotificationsLifecycleFacade notificationsLifecycleFacade;

    @Override
    public void onCreate() {
        super.onCreate();
        //...
        
        // Create an object of the custom facade impl
        notificationsLifecycleFacade = new NotificationsLifecycleFacade();
        // Attach it to react-native-navigation
        setActivityCallbacks(notificationsLifecycleFacade);
    }

    @Override
    public IPushNotification getPushNotification(Context context, Bundle bundle, AppLifecycleFacade defaultFacade, AppLaunchHelper defaultAppLaunchHelper) {
        return new CustomPushNotification(
        	context,
        	bundle,
        	notificationsLifecycleFacade, // Instead of defaultFacade!!!
        	defaultAppLaunchHelper,
        	new JsIOHelper()
		);
    }

}
```

#### Why was this needed?

Raw React-Native projects assume a single activity. `react-native-navigation` inherently allows for multiple activities, thus making the activities lifecycle process an issue of importance. It consequently provides a lifecycle management API of its own your project needs to integrate to.

