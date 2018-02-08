digitreck Android SDK intends to simplify the usage of digitreck features like location sync, real-time tracking and places with a nice fluid API.

Minimum supported Android SDK version: **14**

Minimum supported Google Play Services compatible version: **11.0.2**

## 1. Add gradle dependency

The fastest and easiest way to use **digitreck** in your project is with Gradle.

* **Add digitreck's maven repository to repositories in your build.gradle**
```gradle
repositories {
    maven { url 'https://maven.digitreck.com/public' }
}
```

* **Add digitreck dependencies**
```gradle
implementation 'com.google.android.gms:play-services-location:11.0.2'
implementation 'com.digitreck.android:base:1.4.2'
```


## 2. Initialize the SDK

* **Initiate the SDK**
```java
/* Set up digitreck configuration */
Configuration config = new Configuration.Builder(this)
      .group(YOUR_GROUP_ID)
      .entity(UNIQUE_ENTITY_IDENTIFIER)
      .production(false) /* true: production, false: sandbox */
      .mode(LocationMode.FUSED) /* FUSED or PASSIVE, default: FUSED*/
      .build();

/* Initialize digitreck with the above configuration */
Digitreck.init(config);
```

* **Terminate the SDK**
```java
Digitreck.terminate();
```


## 3. Starting location service

To start syncing device location to repository, extend **DigitreckActivity.java** in your activity and call the following method. 

* **Sync device location to repository**
```java
Digitreck.startSync(this, new OnCancelListener() {
  @Override
  public void onCancel(int reason) {
    /*
     * reason = 1 : location permission denied
     * reason = 2 : location service denied 
     */
  }
});


/*
 * if you need to override onActivityResult(), don't forget the call super.onActivityResult()
 * otherwise, ignore this part
 */
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityResult(requestCode, resultCode, data);
}
```

* **Stoping Location sync**
```java
Digitreck.stopSync();
```

## 4. Next Steps

Congratulations! You have successfully performed the basic **digitreck** integration and the started the location service. Now you are ready to perform tasks like listening location updates, realtime tracking of other devices and listening to places.

### Requesting Location Updates
```java
/* subscribe to location updates */
Digitreck.LocationApi.subscribe(new OnLocationChangeListener() {
    @Override
    public void onLocationChanged(@NonNull Location location) {

    }
});

/* unsubscribe location updates */
Digitreck.LocationApi.unsubscribe();
```

### Real-time tracking
```java
/* get devices to be tracked */
List<String> devicesList = new ArrayList<>();
devicesList.add(DEVICE_ID_1);
devicesList.add(DEVICE_ID_2);

/* subscribe to realtime location updates */
Digitreck.RealtimeSessionsApi.subscribe(new OnRealtimeEventListener(devices) {
    @Override
    public void onUpdate(@NonNull HashMap<String, Location> data) {

    }
});

/* unsubscribe realtime location updates */
Digitreck.RealtimeSessionsApi.unsubscribe();
```

### Places
```java
/* subscribe to places updates */
Digitreck.PlacesApi.subscribe(new OnPlaceUpdateListener() {
    @Override
    public void onEnter(@NonNull Place place) {

    }

    @Override
    public void onExit(@NonNull Place place) {

    }
});

/* unsubscribe places updates */
Digitreck.PlacesApi.unsubscribe();
```