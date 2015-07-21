###SuperAds SDK

###V1.0.0

The SuperAds SDK is design to show ads outside the app.
    
    

### Integration    
    
**Step 1**      
Before integrating the SDK, contect us to get your **APIKey & UnitID**     
> SDK dependency: android V4 support library
    
 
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
            android:process=":com.nativedroid.remote"
            >
        </service>


        <receiver android:name="com.nativedroid.sa.sdk.core.SAReceiver"
            android:enabled="true"
            android:exported="true"
            >
            <intent-filter>
                <action android:name="com.nativedroid.sa.sdk.tick" />
                <action android:name="android.intent.action.DOWNLOAD_COMPLETE"></action>
                <action android:name="android.intent.action.DOWNLOAD_NOTIFICATION_CLICKED"></action>
                <action android:name="android.intent.action.USER_PRESENT"></action>
                <action android:name="android.intent.action.BATTERY_CHANGED"></action>
                <action android:name="android.intent.action.TIME_TICK"></action>
                <action android:name="android.intent.action.BOOT_COMPLETED"></action>
                <action android:name="android.intent.action.QUICKBOOT_POWERON" ></action>
            </intent-filter>
        </receiver>

        <activity
            android:name="com.nativedroid.sa.sdk.ad.AdActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
            </intent-filter>
        </activity>

        <activity
            android:name="com.nativedroid.sa.sdk.ad.wall.AdWallActivity">
        </activity>
    
``` 
    
    
**Step 3**     
To integration the SuperAds SDK, simply just with 1 line of code in your main activity's onCreate() method    
    
```java

 //Initialization the SDK
 SDK sdk = new SDK();
 sdk.start(this, new int[]{00000, 00000, 00000}, "your APIKey", "your H5Link"); 
 // 00000 is your unitIDs    
    
```
 