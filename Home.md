### Installation

This library is hosted on [bintray](https://bintray.com/axay/maven/chat-sdk/0.2.6) and available on jcenter

    repositories {
        jcenter()
    }


Add this dependency to your build.gradle file :

    compile 'ai.vernacular:chat-sdk:0.2.6'

Or if you are using maven :
```xml
<dependency>
  <groupId>ai.vernacular</groupId>
  <artifactId>chat-sdk</artifactId>
  <version>0.2.6</version>
  <type>pom</type>
</dependency>
```
### Usage instructions

#### Initialize the SDK

In the application class :

```java
package package.name;

import android.app.Application;
import ai.vernacular.core.VernacularSdk;


public class App extends Application {

    @Override
    public void onCreate() {
        super.onCreate();

        VernacularSdk.init(this, "YOUR_ACCESS_TOKEN");
    }
}
```

Make sure to add this class to `AndroidManifest.xml`

```xml
<application
    android:name=".App">
    ...

    <activity
            android:name="ai.vernacular.ui.VernacularChatActivity" />
</application>
```
#### Displaying the chat user interface

```java
VernacularChatActivity.start(this, "chat_activity_title");
```
#### [Optional] Add user profile

If you have the basic attributes of the user, you can customize how they are visible in your dashboard
```java
User user = User.init(this)
             .setUserId("unique_user_id")
             .setFirstName("Jane")
             .setLastName("Doe");
```
You can also set custom properties for your user

```java
user.setCustomProperty("custom_field_key", "custom_field_value");
```

And finally call login before starting the activity,

```java
VernacularSdk.login(user);
```

#### [Optional] Add FCM Notifications

**Replace** the dependency in build.gradle with fcm one :

    compile 'ai.vernacular:chat-sdk-fcm:0.2.6'
    compile 'com.google.firebase:firebase-messaging:11.0.2'

Or if you are using maven :
```xml
<dependency>
  <groupId>ai.vernacular</groupId>
  <artifactId>chat-sdk-fcm</artifactId>
  <version>0.2.6</version>
  <type>pom</type>
</dependency>
```
At the bottom of your build.gradle you must add:

`apply plugin: 'com.google.gms.google-services'`

To get firebase console server key follow the instructions on [this](https://github.com/Vernacular-ai/android-sdk/wiki/FCM-Notifications) page.

#### [Optional] Theme VernacularChatActivity

```xml
<style name="VernacularChatTheme" parent="Theme.AppCompat">
    <item name="colorPrimary">@color/colorPrimary</item>
    <item name="colorPrimaryDark">@color/colorPrimaryDark</item>
    <item name="colorAccent">@color/colorAccent</item>
    <item name="android:textSize">14sp</item>
    <item name="android:fontFamily">sans-serif</item>
    <item name="windowActionBar">true</item>
    <item name="windowNoTitle">false</item>
</style>
 ```

Add this style to VernacularChatActivity in AndroidManifest.xml

```xml
<activity
    android:name="ai.vernacular.ui.VernacularChatActivity"
    android:theme="@style/VernacularChatTheme" />
```