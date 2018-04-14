### Step 1. Enable Google services for your app
Go to the [FCM Console](https://console.firebase.google.com/?pli=1) and create a new project following these steps:

Give the project a name and click ‘Create Project’.

![Getting Started Image](https://github.com/Vernacular-ai/android-sdk/blob/master/wiki_images/img001.png)

Once your project is set up, scroll down and select ‘**Get started**’ on the ‘**Notifications**’ card.

![Notification Card Image](https://github.com/Vernacular-ai/android-sdk/blob/master/wiki_images/img002.png)

Enter your app’s package name and click ‘Add App’.

![Add app Image](https://github.com/Vernacular-ai/android-sdk/blob/master/wiki_images/img003.png)

### Step 2. Setup client to receive push
Your google-services.json should automatically download. You’ll need to move that into the same directory as your application level build.gradle.

![Google services json add Image](https://github.com/Vernacular-ai/android-sdk/blob/master/wiki_images/img004.png)

In your apps **build.gradle** you will need to add the following lines to your dependencies (always add the latest version from jcenter):

```
dependencies {
    compile 'ai.vernacular:chat-sdk-fcm:0.4.1'
    compile 'com.google.firebase:firebase-messaging:11.0.2'
}
```
At the bottom of your build.gradle you must add:
```
apply plugin: 'com.google.gms.google-services'
```

It is important that this is at the very end of the file.

### Step 3. Add your Server key to Vernacular.ai console for Android Platform
Finally, click the settings cog and select ‘**Project settings**’, then ‘**Cloud Messaging**’ and copy your Server key.
![Get Server Key Image](https://github.com/Vernacular-ai/android-sdk/blob/master/wiki_images/img005.png)

Open your Vernacular.ai bot settings on [Api Console](https://console.vernacular.ai) and save your Server API key.

### [Optional] Step 4. Setting your FCM icon 
If you want to add a custom icon for your notifications, just add an image named vai_push_icon.png to each of your supported densities. Please note that vector drawables cannot be used here. For example:

```
/res/drawable-xxhdpi/vai_push_icon.png 
/res/drawable-xhdpi/vai_push_icon.png 
/res/drawable-hdpi/vai_push_icon.png
/res/drawable-mdpi/vai_push_icon.png
```
### [Optional] Step 5. Using Vernacular FCM SDK with other FCM setups
This only applies to applications that also use FCM for their own content, or use a third-party service for FCM. You’ll need to update your **FirebaseInstanceIdService** and **FirebaseMessagingService**.

You should have a class that extends FirebaseInstanceIdService. That service is where you get the device token to send to your backend to register for the push. To register for Vernacular SDK notifications set up your FirebaseInstanceIdService like this:

```java
private VernacularPushClient vernacularPushClient = new VernacularPushClient();

@Override public void onTokenRefresh() {
    String refreshedToken = FirebaseInstanceId.getInstance().getToken();
    
    // SEND TOKEN TO OUR CLIENT
    vernacularPushClient.onTokenRefresh(refreshedToken);

    //DO YOUR LOGIC HERE
}
```

You should have a class that extends FirebaseMessagingService. To allow us to listen for our messages set up your FirebaseMessagingService like this:

```java
private VernacularPushClient vernacularPushClient = new VernacularPushClient();

public void onMessageReceived(RemoteMessage remoteMessage) {
    Map message = remoteMessage.getData();
    if (vernacularPushClient.isVernacularMessage(message)) {
        vernacularPushClient.onMessageReceived(getApplication(), message);
    } else {
        //DO YOUR LOGIC HERE
    }
}
```