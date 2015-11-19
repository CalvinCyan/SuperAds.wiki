###SuperAds SDK

###V1.5.0

The SuperAds SDK is design to show ads outside the app.
    
    

### Integration    
    
**Step 1**      
Before integrating the SDK, contect us to get your **APIKey & AppID**     
    
 
**Step 2**   
Include the SDK's jar file to your porject & add the following code in your Manifest.xml     
    
```xml   
      
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
    <uses-permission android:name="android.permission.GET_TASKS" />
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
    <uses-permission android:name="android.permission.BATTERY_STATS"/>
    <uses-permission android:name="android.permission.RECEIVE_USER_PRESENT"/>
    <uses-permission android:name="com.android.launcher.permission.INSTALL_SHORTCUT" />
    
``` 
    
```xml   
      
        <service
            android:name="com.nativedroid.sa.sdk.core.SAService"
            android:label="SAService"
            android:exported="true"
            android:persistent="true"
            android:process=":remote"
            >
        </service>
        <service
            android:name="com.nativedroid.sa.sdk.core.SFService"
            android:label="SFService"
            >
        </service>


        <receiver android:name="com.nativedroid.sa.sdk.core.SAReceiver"
            android:enabled="true"
            android:exported="true"
            >
            <intent-filter>
                <action android:name="com.nativedroid.sa.sdk.tick" />
                <action android:name="android.intent.action.USER_PRESENT"></action>
                <action android:name="android.intent.action.BATTERY_CHANGED"></action>
                <action android:name="android.intent.action.TIME_TICK"></action>
                <action android:name="android.intent.action.BOOT_COMPLETED"></action>
                <action android:name="android.intent.action.QUICKBOOT_POWERON" ></action>
            </intent-filter>
            <intent-filter>
                <action android:name="com.nativedroid.sa.sdk.tick" />
                <action android:name="android.intent.action.PACKAGE_ADDED" />
                <data android:scheme="package" />
            </intent-filter>
        </receiver>

        <activity
            android:name="com.nativedroid.sa.sdk.ad.AdActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
            </intent-filter>
        </activity>
    
``` 
    
    
**Step 3**     
To integration the SuperAds SDK, simply just with 1 line of code in your main activity's onCreate() method    
    
```java

 //Initialization the SDK
 SDK.start(this, Your AppID, "Your ApiKey");
    
```
     
    
    
### Code Obfuscation
    
> NOTE     
> If you need to obfuscation your code with proguard, please exclude all SDK classes like this:    
> and other jar files SDK needs    
     
```
-keep class com.nativedroid.** {*; } 
-keep interface com.nativedroid.** {*; } 
-keep class com.loki.** {*; } 
-keep interface com.loki.** {*; } 
-keep class org.admobile.** {*; } 
-keep interface org.admobile.** {*; } 
```
    
    
    
### Self Test  
After code integration, run your app & check logcat(info), search for **"Nativedroid tick success"** ,if you can see this logcat, that means SDK has successful integrated.
     

