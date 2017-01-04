##  Getting Started

###1. Add gradle dependency

The fastest and easiest way to use **digiTreck** in your project is with Gradle.

* **Add _digiTreck_ maven repository to repositories**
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

* **Add _digitreck-sdk_ dependency, current version for BETA is _0.0.1_**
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

* **Adding AuthListener**
```java
AuthListener mAuthListener = new AuthListener() {
  @Override public void onAuthFailure() {
    //add code to refresh the device auth key
  }
};
```
`onAuthFailure()` is called when sdk fails to authorise the device, you need to call the device_register {see Server page} call to generate new auth-token for the device

* **Initiate the SDK**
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

* **Registering the device**
```java
Device device = new Device();
device.setKey("mucab4cr71b1o6vt9fe01e3idkmdhk2oiq03pgrq0h8r2guaalsjq9jbglqa44not661qknhmv5bt049g");
Digitreck.register(device);
```

* **Getting device fingerprint**
```java
String deviceFingerPrint = Digitreck.getDeviceFingerprint()
```


* **Starting and Stoping Location Uploads**
```java
//starting location uploads
Digitreck.LocationInterface.start(new GPSStateListener() {
   @Override public void onGPSConnected() {
      //triggered when GPS is connected successfully.
   }

   @Override public void onGPSConnectionFailed() {
     //trigger when GPS connection failed.
   }
});

//stoping location uploads
Digitreck.LocationInterface.stop();
```

* **Requesting Location Updates**
```java
private LocationUpdateListener locationListener = new LocationUpdateListener() {
  @Override public void onLocationChanged(Location location) {
    //write your code here
  }
};

//requesting for location updates
Digitreck.LocationInterface.requestUpdates(locationListener);

//cancelling location updates
Digitreck.LocationInterface.cancelUpdates(locationListener);
```

* **Tracking Devices**
```java
TrackingListener trackingListener = new TrackingListener() {
  @Override public void onTrackingEvent(HashMap<String, TrackingData> data) {
    //write your code here
  }
};

//start tracking
String trackingId = "PJ4sFpRgcFGvJ13i8dVPQg==";
Digitreck.TrackingInterface.start(trackingListener, trackingId);

//stop tracking
Digitreck.TrackingInterface.stop();
```