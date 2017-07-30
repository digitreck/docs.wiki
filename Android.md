digitreck Android SDK intends to simplify the usage of digitreck features like location repository, real-time tracking and places with a nice fluid API.

**Minimum Android SDK versions:** 16

**Google Play Services compatible version:** 11.0.2

## 1. Add gradle dependency

The fastest and easiest way to use **digitreck** in your project is with Gradle.

* **Add _digitreck_ maven repository to repositories in project's build.gradle**
```gradle
apply plugin: 'com.android.application'

allprojects {
  repositories {
    jcenter()
    maven {
      url 'http://maven.digitreck.com/public'
    }
  }
}
```

* **Add _digitreck-base_ dependency, current version for BETA is _2.2.1_**
```gradle
compile 'com.digitreck.android:digitreck-base:2.2.1'
```


## 2. Initialize the SDK

If you don't have a custom Application class, create one and specify the name in your AndroidManifest.xml as follows.

```xml
<application
  android:name=".MyApplication">
```

You have to generate an [**Access Key**](https://github.com/digitreck/docs/wiki/User-Guide#access-keys) from **digitreck** dashboard, and add a **meta-data** in your AndroidManifest.xml

```xml
<meta-data 
  android:name="com.digitreck.sdk.key" 
  android:value=REPLACE_WITH_YOUR_ACCESS_KEY/>
```

Integrate the SDK in Application class

* **Initiate the SDK**
```java
OnSetupListener mSetupListener = new OnSetupListener() {
  @Override
  public void onReady(Device device) {
    // triggered on successful setup
  }

  @Override
  public void onFailed(String error) {
    // triggered on setup failed
  }
};

@Override public void onCreate() {
  super.onCreate();

  SdkConfiguration sdkConfiguration = new SdkConfiguration.Builder(this)
        .callback(mSetupListener)
        .offline(false) /* true; run in offline mode with limited functionality */
        .build();
  Digitreck.init(sdkConfiguration);
}
```

* **Terminate the SDK**
```java
Digitreck.terminate();
```



## 3. Next Steps

Congratulations! You have successfully performed the basic **digitreck** integration and are ready to perform tasks like uploading location and tracking other devices.

### Managing location service

* **Starting Location updates**
```java
Digitreck.LocationApi.start(new GPSStateListener() {
  @Override
  public void onPermissionRequired(String[] permissions) {
    // triggered when application requires location permission
  }

  @Override
  public void onGPSConnectionRequired() {
    // triggered when application requests to enable GPS
  }

  @Override
  public void onStarted() {
    // triggered when location service has started successfully
  }
});
```

* **Stoping Location updates**
```java
Digitreck.LocationApi.stop();
```

* **Other utilities**

Notify library when permission is granted
```java
Digitreck.LocationApi.onPermissionGranted();
```

Notify library when GPS is enabled
```java
Digitreck.LocationApi.onGPSEnabled();
```

### Requesting Location Updates
```java
private LocationUpdateListener locationListener = new LocationUpdateListener() {
  @Override
  public void onLocationChanged(Location location) {
    //triggered when location change is detected
  }
};
```

* **Requesting Location Updates**
```java
Digitreck.LocationApi.subscribe(locationListener);
```

* **Cancel Location Updates**
```java
Digitreck.LocationApi.unsubscribe(locationListener);
```

### Real-time tracking
```java
TrackListener trackListener = new TrackListener() {
  @Override
  public void onTrack(HashMap<String, TrackData> data) {
    //triggered when new location data is received
  }
};
```
* **Requesting for tracking**
```java
Digitreck.TrackApi.subscribe(trackListener, TRACKING_ID);
```

* **Cancel tracking**
```java
Digitreck.TrackApi.unsubscribe(trackListener);
```

### Places
```java
PlacesListener placesListener = new PlacesListener() {
  @Override
  public void onEnter(Place place) {
    //when device reaches near some place.
  }

  @Override
  public void onExit(Place place) {
    //when device moves away from already reached place.
  }
};
```

* **Requesting for Place Events**
```java
Digitreck.PlacesApi.subscribe(placesListener);
```

* **Cancel Place Events**
```java
Digitreck.PlacesApi.unsubscribe();
```

* **Adding app local place**
```java
Place place = new Place.Builder(PLACE_LABEL)
              .lat(LATITUDE)
              .lng(LONGITUDE)
              .range(RADIUS)
              .build();
Digitreck.PlacesApi.add(place);
```
* **Remove app local place**
```java
Digitreck.PlacesApi.remove(PLACE_ID);
```