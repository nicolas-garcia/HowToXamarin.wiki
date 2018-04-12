### How to integrate Push notifications from Azure Notification Hub in your Xamarin.Forms application

First, I recommend you to use this [Xamarin plugin](https://github.com/CrossGeeks/PushNotificationPlugin/blob/master/docs/GettingStarted.md).  

Follow the Getting Started documentation, then you should be able to receive notification from APNS (Apple Push Notification Service) and FCM (Firebase Cloud Messaging) but still not ANH (Azure Notification Hub). 

## Android

In order to receive ANH push, you need to register your device on the ANH.

1. Add `Xamarin.Azure.NotificationHubs.Android` NuGet to your android project
1. In your `MainActivity.cs` file, after `PushNotificationManager.Initialize()` call, add the following:

```csharp
        CrossPushNotification.Current.OnTokenRefresh += (source, args) =>
                                                        {
                                                            var hub = new NotificationHub(YOUR_NOTIFICATION_HUB_NAME,
                                                                                          YOUR_NOTIFICATION_HUB_CONNECTION_STRING,
                                                                                          this);
                                                            // Build.Serial is a unique tag for this device. This is the hardware id.
                                                            var tags = new List<string>() { Build.Serial };
                                                            // We have to name our template, you can use whatever you want
                                                            var templateName = "AndroidTpl";
                                                            // This is the template to use for Android Platform, messageParam and dataParam keys should be use by the sender
                                                            var template = "{\"data\":{\"message\":\"$(messageParam)\",\"data\":\"$(dataParam)\"}}";
                                                            // Unregister potential previous template for this device
                                                            // I don't know if this is really needed
                                                            hub.UnregisterTemplate(templateName);
                                                            // Then register the template for this device
                                                            hub.RegisterTemplate(args.Token, templateName, template, tags.ToArray());
                                                        };
```

## iOS

In order to receive ANH push, you need to register your device on the ANH.

1. Add `Xamarin.Azure.NotificationHubs.iOS` NuGet to your iOS project
1. In your `AppDelegate.cs` file, in `RegisteredForRemoteNotifications()` method, add the following:

```csharp
        public override async void RegisteredForRemoteNotifications(UIApplication application, NSData deviceToken)
        {
            var hub = new SBNotificationHub(App.NotificationHubKey, App.NotificationHubName);
            var tags = new List<string> {UIDevice.CurrentDevice.IdentifierForVendor.AsString()};
            await hub.UnregisterTemplateAsyncAsync(PushNotificationTemplateName);

            await hub.RegisterTemplateAsyncAsync(deviceToken, PushNotificationTemplateName, PushNotificationTemplate,
                                                 PushNotificationExpiryTemplate, new NSSet(tags.ToArray()));
            PushNotificationManager.DidRegisterRemoteNotifications(deviceToken);
        }
```