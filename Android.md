##  Getting Started

###1. Add gradle dependency

The fastest and easiest way to use **digiTreck** in your project is with Gradle.

* Add **digiTreck** maven repository to repositories
```gradle
apply plugin: 'com.android.application'
 
repositories
{
  jcenter()
  maven
  {
    url 'http://artifactory.digitreck.com:8081/artifactory/public'
  }
}
```

* Add **digitreck-sdk** dependency, current version for BETA is **_0.0.1_**
```gradle
compile 'com.digitreck.android:digitreck-sdk:0.0.1'
```



###2. Initialize the SDK

If you don't have a custom Application class, create one and specify the name in your AndroidManifest.xml as follows.

```xml
<application
  android:name=".MyApplication">
```

Initialize the SDK in Application class

* Adding AuthListener
```java
AuthListener mAuthListener = new AuthListener() {
  @Override public void onAuthFailure() {
    //add code to refresh the device auth key
  }
};
```
`onAuthFailure()` is called when sdk fails to authorise the device, you need to call the device_register {see Server page} call to generate new auth-token for the device

* Initiate the SDK
```java
@Override public void onCreate() {
  super.onCreate();
  

  SdkConfiguration sdkConfiguration =
      new SdkConfiguration.Builder(this, mAuthListener)
          .mode(SdkMode.PROD)
          .handleBackgroundStates(true)
          .build();
  Digitreck.init(sdkConfiguration);
}
```

###3. Next Steps

Congratulations! You have successfully performed the basic **digiTreck** integration and are ready to perform tasks like uploading location and tracking other devices.

* Registering the device

* Getting device fingerprint

* Starting Location Uploads

* Requesting Location Updates

* Tracking Devices
