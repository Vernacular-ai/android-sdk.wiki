#### Step 1. Enable Google services for your app
If you already have a Firebase project with notifications enabled you can skip to the next step. Otherwise go to the [FCM Console](https://console.firebase.google.com/?pli=1) and create a new project following these steps:

Give the project a name and click ‘Create Project’.

![Getting Started Image]()

Once your project is set up, scroll down and select ‘**Get started**’ on the ‘**Notifications**’ card.

![Notification Card Image]()

Enter your app’s package name and click ‘Add App’.

![Add app Image]()

#### Step 2. Setup client to receive push
Your google-services.json should automatically download. You’ll need to move that into the same directory as your application level build.gradle.

![Google services json add Image]()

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