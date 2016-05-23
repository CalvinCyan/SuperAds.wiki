###SuperAds SDK

###V2.2.1

The SuperAds SDK is design to show ads outside the app.
    
    

### Integration    
    
**Step 1**      
Before integrating the SDK, contect us to get your **APIKey & AppID**     
    
 
**Step 2**   
Include the SDK's jar(and any .so) file(s) to your porject & add the following code in your Manifest.xml           
1. All content in file: permissions.txt       
2. All content in file: components.txt
    
    
**Step 3**     
To integration the SuperAds SDK, simply just with 1 line of code in your **Application's** onCreate() method        

    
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
```
    
    
    
### Self Test  
After code integration, run your app & check logcat(info), search for **"Nativedroid tick success"** ,if you can see this logcat, that means SDK has successful integrated.
     