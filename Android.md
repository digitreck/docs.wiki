digitreck Android SDK intends to simplify the usage of digitreck features like location repository, real-time tracking and places with a nice fluid API.

**Supported Android SDK versions:** 16+

**Supported Google Play Services compatible version:** 11.0.2+

## 1. Add gradle dependency

The fastest and easiest way to use **digitreck** in your project is with Gradle.

* **Add _digitreck_ maven repository to repositories in project's build.gradle**
```gradle
apply plugin: 'com.android.application'

allprojects {
  repositories {
    jcenter()
    maven {
      url 'https://maven.digitreck.com/public'
    }
  }
}
```

* **Add _digitreck-base_ dependency**
```gradle
compile 'com.google.android.gms:play-services-location:11.0.2'
compile 'com.digitreck.android:base:1.0.6'
```


## 2. Initialize the SDK

Integrate the SDK in Application class

* **Initiate the SDK**
```java
OnSetupListener setupListener = new OnSetupListener() {
  @Override
  public void onReady(String device) {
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
        .group(YOUR_GROUP_ID)
        .callback(setupListener)
        .environment(Environment.PROD) /* PROD or SANDBOX */
        .mode(LocationMode.FUSED) /* FUSED or PASSIVE */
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
Digitreck.LocationApi.start(new OnLocationServiceEventListener() {
  @Override
  public void onPermissionRequired(String[] permissions) {
    // triggered when application requires location permission
  }

  @Override
  public void onLocationServiceRequired() {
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
Digitreck.LocationApi.onLocationServiceEnabled();
```

### Requesting Location Updates
```java
private OnLocationChangeListener locationListener = new OnLocationChangeListener() {
  @Override
  public void onLocationChanged(@Nonnull Location location) {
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
OnRealtimeEventListener realtimeListener = new OnRealtimeEventListener() {
  @Override
  public void onUpdate(@Nonnull HashMap<String, Location> data) {
    //triggered when new location data is received
  }
};
```
* **Requesting for tracking**
```java
Digitreck.TrackApi.subscribe(realtimeListener, TRACKING_ID);
```

* **Cancel tracking**
```java
Digitreck.TrackApi.unsubscribe(realtimeListener);
```

### Places
```java
OnPlaceUpdateListener placesListener = new OnPlaceUpdateListener() {
  @Override
  public void onEnter(@Nonnull Place place) {
    //when device reaches near some place.
  }

  @Override
  public void onExit(@Nonnull Place place) {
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
Digitreck.PlacesApi.unsubscribe(placesListener);
```