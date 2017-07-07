#### Step 1. Enable Google services for your app
If you already have a Firebase project with notifications enabled you can skip to the next step. Otherwise go to the [FCM Console](https://console.firebase.google.com/?pli=1) and create a new project following these steps:

Give the project a name and click ‘Create Project’.

![Getting Started Image](https://github.com/Vernacular-ai/android-sdk/blob/dev/wiki_images/img001.png)

Once your project is set up, scroll down and select ‘**Get started**’ on the ‘**Notifications**’ card.

![Notification Card Image](https://github.com/Vernacular-ai/android-sdk/blob/dev/wiki_images/img002.png)

Enter your app’s package name and click ‘Add App’.

![Add app Image](https://github.com/Vernacular-ai/android-sdk/blob/dev/wiki_images/img003.png)

#### Step 2. Setup client to receive push
Your google-services.json should automatically download. You’ll need to move that into the same directory as your application level build.gradle.

![Google services json add Image](https://github.com/Vernacular-ai/android-sdk/blob/dev/wiki_images/img004.png)

In your apps **build.gradle** you will need to add the following lines to your dependencies:

```
dependencies {
    compile 'ai.vernacular:chat-sdk-fcm:0.2.0'
    compile 'com.google.firebase:firebase-messaging:11.0.2'
}
```
At the bottom of your build.gradle you must add:
```
apply plugin: 'com.google.gms.google-services'
```

It is important that this is at the very end of the file.

#### Step 3. Add your Server key to Vernacular.ai console for Android Platform
Finally, click the settings cog and select ‘**Project settings**’, then ‘**Cloud Messaging**’ and copy your Server key.
![Get Server Key Image](https://github.com/Vernacular-ai/android-sdk/blob/dev/wiki_images/img005.png)

Open your Vernacular.ai bot settings on [Api Console](https://console.vernacular.ai) and save your Server API key.